<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { BaseButton, BaseCard, BaseEmptyState, BaseModal, BaseSkeleton } from '@/components/base'
import StripeProfileCard from '@/components/stripe/StripeProfileCard.vue'
import StripeProfileSearch from '@/components/stripe/StripeProfileSearch.vue'
import api from '@/services/api.service'
import { apiErrorMessage } from '@/stores/clients'
import { useToast } from '@/composables/useToast'
import { useConfirm } from '@/composables/useConfirm'
import { useFormat } from '@/composables/useFormat'
import type { Client, StripeFicha } from '@/types'

/** Stripe del cliente (perfiles, suscripción, cargos) y sus recargas CRM aparte. */
const props = defineProps<{ client: Client }>()
const emit = defineEmits<{ changed: [] }>()

const toast = useToast()
const { confirm } = useConfirm()
const { formatMoney, formatDateShort } = useFormat()

const ficha = ref<StripeFicha | null>(null)
const loading = ref(false)
const error = ref<string | null>(null)
const busyId = ref<string | null>(null)
const searchOpen = ref(false)

async function load() {
  loading.value = true
  error.value = null
  try {
    ficha.value = await api.stripeFicha(props.client._id)
  } catch (e) {
    error.value = apiErrorMessage(e, 'No se pudo leer Stripe')
  } finally {
    loading.value = false
  }
}

onMounted(load)

async function link(stripeCustomerId: string) {
  busyId.value = stripeCustomerId
  try {
    const r = await api.stripeLinkCustomer({ clientId: props.client._id, stripeCustomerId })
    const n = r.pendientes?.length || 0
    toast.success('Perfil vinculado', n ? `Se aplicaron ${n} cargos que esperaban en la bandeja.` : r.message)
    searchOpen.value = false
    emit('changed')
    await load()
  } catch (e) {
    toast.error('No se pudo vincular', apiErrorMessage(e))
  } finally {
    busyId.value = null
  }
}

async function unlink(stripeCustomerId: string) {
  const ok = await confirm({
    title: 'Desvincular perfil de Stripe',
    message: `Los pagos nuevos de ${stripeCustomerId} dejarán de registrarse solos en ${props.client.name}. Lo ya registrado no cambia.`,
    confirmLabel: 'Desvincular',
    variant: 'danger',
    icon: 'fa-solid fa-link-slash',
  })
  if (!ok) return
  busyId.value = stripeCustomerId
  try {
    await api.stripeUnlinkCustomer(props.client._id, stripeCustomerId)
    toast.success('Perfil desvinculado', props.client.name)
    emit('changed')
    await load()
  } catch (e) {
    toast.error('No se pudo desvincular', apiErrorMessage(e))
  } finally {
    busyId.value = null
  }
}

const searchQuery = () => props.client.contactEmail || props.client.contactName || props.client.name
</script>

<template>
  <div class="st">
    <div v-if="loading && !ficha" class="st" aria-busy="true">
      <BaseSkeleton height="180px" radius="14px" />
      <BaseSkeleton height="120px" radius="14px" />
    </div>

    <div v-else-if="error" class="st__error" role="alert">
      <span>{{ error }}</span>
      <BaseButton size="sm" variant="ghost" @click="load">Reintentar</BaseButton>
    </div>

    <template v-else-if="ficha">
      <BaseCard title="Stripe" icon="fa-brands fa-stripe-s">
        <div class="st__body">
          <p v-if="!ficha.configurado" class="st__muted">Stripe no está configurado en Finanzas.</p>

          <p v-if="ficha.suscripcion" class="st__sub">
            <i class="fa-solid fa-rotate" aria-hidden="true" />
            <span>
              Cobra solo: <strong>{{ ficha.suscripcion.producto }}</strong> ·
              {{ formatMoney(ficha.suscripcion.monto) }}
              <template v-if="ficha.suscripcion.proximoCobro">
                · próximo cobro <strong>{{ formatDateShort(ficha.suscripcion.proximoCobro) }}</strong>
              </template>
            </span>
          </p>

          <StripeProfileCard v-for="perfil in ficha.perfiles" :key="perfil.id" :perfil="perfil">
            <template #actions>
              <BaseButton
                size="sm"
                variant="ghost"
                icon="fa-solid fa-link-slash"
                :loading="busyId === perfil.id"
                @click="unlink(perfil.id)"
              >
                Desvincular
              </BaseButton>
            </template>
          </StripeProfileCard>

          <template v-if="!ficha.perfiles.length && ficha.configurado">
            <p class="st__muted">Sin perfil de Stripe vinculado.</p>
            <ul v-if="ficha.sugeridos.length" class="st__sug" aria-label="Perfiles con su correo">
              <li v-for="s in ficha.sugeridos" :key="s.id">
                <span><strong>{{ s.nombre }}</strong> · {{ s.email }} <span class="st__muted">(mismo correo)</span></span>
                <BaseButton size="sm" icon="fa-solid fa-link" :loading="busyId === s.id" @click="link(s.id)">
                  Vincular
                </BaseButton>
              </li>
            </ul>
          </template>

          <div v-if="ficha.configurado">
            <BaseButton variant="outline" icon="fa-solid fa-magnifying-glass" @click="searchOpen = true">
              {{ ficha.perfiles.length ? 'Vincular otro perfil' : 'Vincular perfil de Stripe' }}
            </BaseButton>
          </div>
        </div>
      </BaseCard>

      <BaseCard title="CRM (recargas)" icon="fa-solid fa-bolt">
        <div class="st__body">
          <p class="st__note">No cuenta como pago del servicio.</p>
          <dl class="st__totals">
            <div>
              <dt>Este mes</dt>
              <dd>{{ formatMoney(ficha.crm.mesActual) }}</dd>
            </div>
            <div>
              <dt>Total</dt>
              <dd>{{ formatMoney(ficha.crm.total) }}</dd>
            </div>
          </dl>
          <ul v-if="ficha.crm.ultimos.length" class="st__crm">
            <li v-for="r in ficha.crm.ultimos" :key="r.chargeId">
              <strong>{{ formatMoney(r.monto) }}</strong>
              <span class="st__muted">{{ formatDateShort(r.fecha) }}</span>
              <span v-if="r.descripcion" class="st__muted st__desc">{{ r.descripcion }}</span>
            </li>
          </ul>
          <BaseEmptyState v-else size="sm" icon="fa-solid fa-bolt" title="Sin recargas" message="No hay recargas CRM registradas." />
        </div>
      </BaseCard>
    </template>

    <BaseModal v-model="searchOpen" title="Vincular perfil de Stripe" icon="fa-brands fa-stripe-s" size="lg">
      <StripeProfileSearch v-if="searchOpen" :initial-query="searchQuery()">
        <template #actions="{ perfil }">
          <span v-if="perfil.vinculado && perfil.vinculado.clientId !== client._id" class="st__muted">
            Ya es de {{ perfil.vinculado.nombre }}
          </span>
          <span v-else-if="perfil.vinculado" class="st__muted">Ya vinculado</span>
          <BaseButton v-else size="sm" icon="fa-solid fa-link" :loading="busyId === perfil.id" @click="link(perfil.id)">
            Vincular
          </BaseButton>
        </template>
      </StripeProfileSearch>
    </BaseModal>
  </div>
</template>

<style scoped lang="scss">
.st,
.st__body {
  @include flex-col($sp-4);
}

.st__error {
  @include flex(row, flex-start, center, $sp-3);
  flex-wrap: wrap;
  padding: $sp-3 $sp-4;
  border-radius: $radius-sm;
  background: $alert-error-bg;
  color: $alert-error;
}

.st__muted {
  font-size: $fs-xs;
  color: $text-secondary;
}

.st__sub {
  @include flex(row, flex-start, flex-start, $sp-2);
  padding: $sp-3;
  border-radius: $radius-sm;
  background: $alert-info-bg;
  font-size: $fs-sm;

  i {
    color: $alert-info;
    margin-top: 3px;
  }
}

.st__sug {
  @include flex-col($sp-2);

  li {
    @include flex-between(center, $sp-2);
    flex-wrap: wrap;
    font-size: $fs-sm;
    overflow-wrap: anywhere;
  }
}

.st__note {
  font-size: $fs-xs;
  font-weight: 700;
  color: $alert-warning;
}

.st__totals {
  @include flex(row, flex-start, flex-start, $sp-6);

  dt {
    @include label-text;
  }

  dd {
    font-size: $fs-lg;
    font-weight: 800;
    color: $primary-dark;
  }
}

.st__crm {
  @include flex-col($sp-2);

  li {
    @include flex(row, flex-start, baseline, $sp-2);
    flex-wrap: wrap;
    font-size: $fs-sm;
  }
}

.st__desc {
  @include truncate;
  max-width: 36ch;
}
</style>
