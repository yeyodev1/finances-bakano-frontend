<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { BaseBadge, BaseButton, BaseEmptyState, BaseModal, BasePagination, BaseSkeleton, BaseTextarea } from '@/components/base'
import ExcessChoiceModal, { type PagoPrevio } from '@/components/stripe/ExcessChoiceModal.vue'
import ClientFormModal from '../ClientsView/ClientFormModal.vue'
import ClientPickerModal from './ClientPickerModal.vue'
import { useStripeInboxStore } from '@/stores/submissions'
import { apiErrorMessage } from '@/stores/clients'
import { useToast } from '@/composables/useToast'
import { useFormat } from '@/composables/useFormat'
import type { Client, StripeBandejaItem } from '@/types'

/**
 * Cargos de Stripe que no se pudieron aplicar solos: sin cliente o posible
 * duplicado. Se agrupan por perfil porque la mayoría son recargas CRM del mismo
 * perfil (el backend no tiene descarte masivo: se descartan de a uno).
 */
const store = useStripeInboxStore()
const toast = useToast()
const { formatMoney, formatDateShort } = useFormat()

interface Grupo {
  key: string
  nombre: string
  email: string | null
  items: StripeBandejaItem[]
  crm: StripeBandejaItem[]
}

const grupos = computed<Grupo[]>(() => {
  const map = new Map<string, Grupo>()
  for (const item of store.items) {
    const key = item.customerId || item.chargeId
    let g = map.get(key)
    if (!g) {
      g = { key, nombre: item.nombre || item.email || 'Sin nombre', email: item.email, items: [], crm: [] }
      map.set(key, g)
    }
    g.items.push(item)
    if (item.esCrm) g.crm.push(item)
  }
  return [...map.values()]
})

async function load(pagina = store.pagina) {
  await store.fetch(pagina)
  if (store.error) toast.error('No se pudo cargar la bandeja', store.error)
}

onMounted(() => load(1))

// ── Asignar ────────────────────────────────────────────────────
const dup = ref<{ item: StripeBandejaItem; clientId: string; mensaje: string; pagos: PagoPrevio[] } | null>(null)
const dupOpen = ref(false)

async function assign(item: StripeBandejaItem, clientId: string, destino?: 'mes_siguiente' | 'saldo_a_favor') {
  try {
    const r = await store.assign({ chargeId: item.chargeId, clientId, destino })
    dupOpen.value = false
    toast.success('Pago asignado', r.mensaje)
  } catch (error) {
    const e = error as { status?: number; data?: { codigo?: string; detalle?: { pagos?: PagoPrevio[] } } }
    if (e.status === 409 && e.data?.codigo === 'POSIBLE_DUPLICADO' && !destino) {
      dup.value = { item, clientId, mensaje: apiErrorMessage(error), pagos: e.data.detalle?.pagos ?? [] }
      dupOpen.value = true
      return
    }
    toast.error('No se pudo asignar', apiErrorMessage(error))
  }
}

function onDupChoose(destino: 'mes_siguiente' | 'saldo_a_favor') {
  if (dup.value) void assign(dup.value.item, dup.value.clientId, destino)
}

// ── Elegir otro cliente ────────────────────────────────────────
const pickerFor = ref<StripeBandejaItem | null>(null)
const pickerOpen = ref(false)

function openPicker(item: StripeBandejaItem) {
  pickerFor.value = item
  pickerOpen.value = true
}

function onPicked(client: Client) {
  pickerOpen.value = false
  if (pickerFor.value) void assign(pickerFor.value, client._id)
}

// ── Crear cliente con este pago ────────────────────────────────
const createFrom = ref<StripeBandejaItem | null>(null)
const createOpen = ref(false)

function openCreate(item: StripeBandejaItem) {
  createFrom.value = item
  createOpen.value = true
}

function onCreated() {
  // El alta aplica el cargo y lo saca de la bandeja (y los demás del mismo perfil).
  void load()
  void store.count()
}

// ── Descartar (uno o todas las recargas CRM de un perfil) ──────
const discard = ref<{ items: StripeBandejaItem[]; titulo: string } | null>(null)
const discardOpen = ref(false)
const motivo = ref('')
const discarding = ref(false)
const discardError = ref('')

function openDiscard(items: StripeBandejaItem[], titulo: string) {
  discard.value = { items, titulo }
  motivo.value = items.every((i) => i.esCrm) ? 'Recarga CRM de un perfil sin cliente' : ''
  discardError.value = ''
  discardOpen.value = true
}

async function confirmDiscard() {
  if (!discard.value) return
  if (motivo.value.trim().length < 3) {
    discardError.value = 'Di por qué lo sacas de la bandeja.'
    return
  }
  discarding.value = true
  let ok = 0
  const fallos: string[] = []
  for (const item of discard.value.items) {
    try {
      await store.dismiss(item.chargeId, motivo.value.trim())
      ok++
    } catch (error) {
      fallos.push(apiErrorMessage(error))
    }
  }
  discarding.value = false
  discardOpen.value = false
  if (ok) toast.success(ok === 1 ? 'Cargo descartado' : `${ok} cargos descartados`, 'Ya no están en la bandeja.')
  if (fallos.length) toast.error('Algunos no se pudieron descartar', fallos[0])
  if (!store.items.length && store.total) void load()
}
</script>

<template>
  <div class="inbox">
    <header class="inbox__header">
      <div>
        <h1><i class="fa-brands fa-stripe-s" aria-hidden="true" /> Pagos de Stripe por asignar</h1>
        <p v-if="store.total">
          {{ store.total }} cargos de {{ store.perfiles }} perfiles. Las recargas CRM no cuentan como pago del servicio.
        </p>
      </div>
      <BaseButton variant="ghost" icon="fa-solid fa-rotate" :loading="store.loading" @click="load()">Actualizar</BaseButton>
    </header>

    <div v-if="store.loading && !store.items.length" class="inbox__list" aria-busy="true">
      <p class="inbox__hint" role="status">Leyendo Stripe… puede tardar unos segundos.</p>
      <BaseSkeleton v-for="n in 4" :key="n" height="140px" radius="14px" />
    </div>

    <div v-else-if="store.error && !store.items.length" class="inbox__error" role="alert">
      <span>{{ store.error }}</span>
      <BaseButton size="sm" variant="ghost" @click="load()">Reintentar</BaseButton>
    </div>

    <BaseEmptyState
      v-else-if="!store.items.length"
      icon="fa-solid fa-circle-check"
      title="Nada por asignar"
      message="Todos los pagos de Stripe están en su cliente."
    />

    <template v-else>
      <section v-for="g in grupos" :key="g.key" class="grupo" :aria-label="`Perfil ${g.nombre}`">
        <header class="grupo__head">
          <div class="grupo__who">
            <p class="grupo__name">{{ g.nombre }}</p>
            <p class="grupo__meta">{{ g.email || 'Sin correo' }} · {{ g.items.length }} {{ g.items.length === 1 ? 'cargo' : 'cargos' }}</p>
          </div>
          <BaseButton
            v-if="g.crm.length > 1"
            size="sm"
            variant="outline"
            icon="fa-solid fa-broom"
            @click="openDiscard(g.crm, `las ${g.crm.length} recargas CRM de ${g.nombre}`)"
          >
            Descartar todas las recargas CRM ({{ g.crm.length }})
          </BaseButton>
        </header>

        <ul class="grupo__items">
          <li v-for="item in g.items" :key="item.chargeId" class="cargo" :aria-busy="store.workingId === item.chargeId">
            <div class="cargo__info">
              <p class="cargo__monto">
                {{ item.monto === null ? 'Monto no disponible' : formatMoney(item.monto) }}
                <span class="cargo__fecha">{{ formatDateShort(item.fecha) }}</span>
              </p>
              <p class="cargo__producto">{{ item.producto || item.descripcion || 'Sin producto' }}</p>
              <div class="cargo__tags">
                <BaseBadge v-if="item.esCrm" size="sm" variant="info" icon="fa-solid fa-bolt" label="Recarga CRM" />
                <BaseBadge
                  v-if="item.motivo === 'posible_duplicado'"
                  size="sm"
                  variant="danger"
                  label="Posible duplicado"
                />
                <a :href="item.stripeUrl" target="_blank" rel="noopener" class="cargo__link">
                  Ver en Stripe <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true" />
                </a>
              </div>
              <p v-if="item.detalle && item.motivo === 'posible_duplicado'" class="cargo__detalle">{{ item.detalle }}</p>
            </div>

            <div class="cargo__actions">
              <BaseButton
                v-if="item.sugerencias[0]"
                icon="fa-solid fa-check"
                :title="item.sugerencias[0].motivo"
                :loading="store.workingId === item.chargeId"
                :disabled="!!store.workingId"
                @click="assign(item, item.sugerencias[0].clientId)"
              >
                Es de {{ item.sugerencias[0].nombre }}
              </BaseButton>
              <p v-if="item.sugerencias[0]" class="cargo__motivo">{{ item.sugerencias[0].motivo }}</p>
              <div class="cargo__more">
                <BaseButton size="sm" variant="outline" :disabled="!!store.workingId" @click="openPicker(item)">
                  Elegir otro cliente
                </BaseButton>
                <BaseButton size="sm" variant="outline" :disabled="!!store.workingId || item.monto === null" @click="openCreate(item)">
                  Crear cliente con este pago
                </BaseButton>
                <BaseButton
                  size="sm"
                  variant="ghost"
                  :disabled="!!store.workingId"
                  @click="openDiscard([item], `el cargo de ${item.monto === null ? '' : formatMoney(item.monto)}`)"
                >
                  Descartar
                </BaseButton>
              </div>
            </div>
          </li>
        </ul>
      </section>

      <BasePagination
        v-if="store.paginas > 1"
        :page="store.pagina"
        :pages="store.paginas"
        :total="store.total"
        :limit="40"
        item-label="cargos"
        :disabled="store.loading"
        @update:page="load"
      />
    </template>

    <ClientPickerModal v-model="pickerOpen" :initial-query="pickerFor?.nombre || ''" @pick="onPicked" />
    <ClientFormModal v-model="createOpen" :client="null" :from-charge="createFrom" @saved="onCreated" />
    <ExcessChoiceModal
      v-model="dupOpen"
      :mensaje="dup?.mensaje || ''"
      :pagos="dup?.pagos || []"
      :loading="!!store.workingId"
      @choose="onDupChoose"
    />

    <BaseModal v-model="discardOpen" title="Descartar de la bandeja" icon="fa-solid fa-broom" size="sm">
      <div class="discard">
        <p>Vas a sacar {{ discard?.titulo }}. No se registra como pago ni como recarga de ningún cliente.</p>
        <BaseTextarea v-model="motivo" label="Motivo" :rows="2" :error="discardError" required />
      </div>
      <template #footer>
        <BaseButton variant="ghost" @click="discardOpen = false">Cancelar</BaseButton>
        <BaseButton variant="danger" icon="fa-solid fa-broom" :loading="discarding" @click="confirmDiscard">
          Descartar {{ discard && discard.items.length > 1 ? `(${discard.items.length})` : '' }}
        </BaseButton>
      </template>
    </BaseModal>
  </div>
</template>

<style scoped lang="scss">
.inbox {
  @include flex-col($sp-5);
  padding-bottom: $sp-10;
}

.inbox__header {
  @include flex-col($sp-3);

  @include md {
    @include flex-between(flex-end, $sp-4);
  }

  h1 {
    @include flex(row, flex-start, center, $sp-3);
    font-size: $fs-xl;
    font-weight: 800;
    color: $primary-dark;

    i {
      color: $primary;
    }
  }

  p {
    font-size: $fs-xs;
    color: $text-secondary;
    margin-top: $sp-1;
  }
}

.inbox__list {
  @include flex-col($sp-3);
}

.inbox__hint {
  font-size: $fs-xs;
  color: $text-secondary;
}

.inbox__error {
  @include flex(row, flex-start, center, $sp-3);
  flex-wrap: wrap;
  padding: $sp-3 $sp-4;
  border-radius: $radius-sm;
  background: $alert-error-bg;
  color: $alert-error;
}

.grupo {
  @include card($sp-4);
  @include flex-col($sp-3);
}

.grupo__head {
  @include flex-between(center, $sp-3);
  flex-wrap: wrap;
}

.grupo__name {
  font-weight: 700;
  color: $primary-dark;
  overflow-wrap: anywhere;
}

.grupo__meta {
  font-size: $fs-xs;
  color: $text-secondary;
  overflow-wrap: anywhere;
}

.grupo__items {
  @include flex-col($sp-2);
}

.cargo {
  @include flex-col($sp-3);
  padding: $sp-3;
  border-radius: $radius-sm;
  border: 1px solid $border-color;

  @include lg {
    @include flex-between(center, $sp-4);
  }

  &[aria-busy='true'] {
    opacity: 0.6;
  }
}

.cargo__info {
  @include flex-col($sp-1);
  min-width: 0;
}

.cargo__monto {
  font-size: $fs-md;
  font-weight: 800;
  color: $primary-dark;
}

.cargo__fecha {
  margin-left: $sp-2;
  font-size: $fs-xs;
  font-weight: 500;
  color: $text-secondary;
}

.cargo__producto,
.cargo__motivo,
.cargo__detalle {
  font-size: $fs-xs;
  color: $text-secondary;
  overflow-wrap: anywhere;
}

.cargo__detalle {
  color: $alert-error;
}

.cargo__tags {
  @include flex(row, flex-start, center, $sp-2);
  flex-wrap: wrap;
}

.cargo__link {
  font-size: $fs-xs;
  font-weight: 600;
  color: $primary;

  &:focus-visible {
    @include focus-ring;
  }
}

.cargo__actions {
  @include flex-col($sp-2);

  @include lg {
    align-items: flex-end;
    flex: 0 0 auto;
    max-width: 50%;
  }
}

.cargo__more {
  @include flex(row, flex-start, center, $sp-2);
  flex-wrap: wrap;

  @include lg {
    justify-content: flex-end;
  }
}

.discard {
  @include flex-col($sp-3);
  font-size: $fs-sm;
}
</style>
