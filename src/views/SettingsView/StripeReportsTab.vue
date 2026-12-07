<script setup lang="ts">
import { reactive } from 'vue'
import { BaseButton, BaseCard, BaseEmptyState, BaseSkeleton } from '@/components/base'
import api from '@/services/api.service'
import { apiErrorMessage } from '@/stores/clients'
import { useFormat } from '@/composables/useFormat'

/**
 * Reportes de limpieza de Stripe, solo lectura: nunca se manda `aplicar`.
 * Corregir es a mano (en Cobros o en Stripe).
 */
interface CrmEnServicio {
  revisados: number
  encontrados: number
  filas: Array<{ pagoId: string; cliente: string; periodo: string; monto: number; cargo: string; stripe?: string; veredicto: string }>
}
interface SubsRepetidas {
  revisadas: number
  filas: Array<{
    customerId: string
    cliente: string | null
    producto: string
    monto: number
    intervalo: string | null
    cobraDeMasPorPeriodo: number
    suscripciones: Array<{ id: string; estado: string; url: string }>
  }>
}

const { formatMoney, formatPeriod } = useFormat()

const crm = reactive({ loading: false, error: '', data: null as CrmEnServicio | null })
const subs = reactive({ loading: false, error: '', data: null as SubsRepetidas | null })

async function run<T>(state: { loading: boolean; error: string; data: T | null }, que: 'crm-en-servicio' | 'suscripciones-repetidas') {
  state.loading = true
  state.error = ''
  try {
    state.data = await api.stripeReporte<T>(que)
  } catch (e) {
    state.error = apiErrorMessage(e, 'No se pudo generar el reporte')
  } finally {
    state.loading = false
  }
}
</script>

<template>
  <div class="rep">
    <BaseCard title="CRM contado como servicio" icon="fa-solid fa-bolt" subtitle="Pagos del servicio que en Stripe son recargas o planes del CRM.">
      <div class="rep__body">
        <BaseButton
          variant="outline"
          icon="fa-solid fa-magnifying-glass-chart"
          :loading="crm.loading"
          @click="run(crm, 'crm-en-servicio')"
        >
          {{ crm.data ? 'Volver a revisar' : 'Revisar' }}
        </BaseButton>
        <p v-if="crm.loading" class="rep__muted" role="status">Leyendo Stripe… puede tardar un minuto.</p>
        <BaseSkeleton v-if="crm.loading && !crm.data" height="48px" :count="3" />
        <p v-else-if="crm.error" class="rep__error" role="alert">{{ crm.error }}</p>
        <template v-else-if="crm.data">
          <p class="rep__muted">{{ crm.data.encontrados }} de {{ crm.data.revisados }} pagos con cargo de Stripe.</p>
          <BaseEmptyState v-if="!crm.data.filas.length" size="sm" icon="fa-solid fa-circle-check" title="Todo en orden" message="Ningún cargo de CRM está como pago del servicio." />
          <ul v-else class="rep__list">
            <li v-for="f in crm.data.filas" :key="f.pagoId">
              <p><strong>{{ f.cliente }}</strong> · {{ formatPeriod(f.periodo) }} · {{ formatMoney(f.monto) }}</p>
              <p class="rep__muted">{{ f.veredicto }}<template v-if="f.stripe"> · {{ f.stripe }}</template></p>
              <a :href="`https://dashboard.stripe.com/payments/${f.cargo}`" target="_blank" rel="noopener" class="rep__link">
                {{ f.cargo }} <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true" />
              </a>
            </li>
          </ul>
        </template>
      </div>
    </BaseCard>

    <BaseCard title="Suscripciones repetidas" icon="fa-solid fa-clone" subtitle="Perfiles con dos suscripciones iguales: cobran dos veces cada mes.">
      <div class="rep__body">
        <BaseButton
          variant="outline"
          icon="fa-solid fa-magnifying-glass-chart"
          :loading="subs.loading"
          @click="run(subs, 'suscripciones-repetidas')"
        >
          {{ subs.data ? 'Volver a revisar' : 'Revisar' }}
        </BaseButton>
        <BaseSkeleton v-if="subs.loading && !subs.data" height="48px" :count="3" />
        <p v-else-if="subs.error" class="rep__error" role="alert">{{ subs.error }}</p>
        <template v-else-if="subs.data">
          <p class="rep__muted">{{ subs.data.revisadas }} suscripciones vivas revisadas. Anularlas es a mano en Stripe.</p>
          <BaseEmptyState v-if="!subs.data.filas.length" size="sm" icon="fa-solid fa-circle-check" title="Todo en orden" message="No hay suscripciones repetidas." />
          <ul v-else class="rep__list">
            <li v-for="f in subs.data.filas" :key="f.customerId + f.producto">
              <p><strong>{{ f.cliente || f.customerId }}</strong> · {{ f.producto }} · {{ formatMoney(f.monto) }}</p>
              <p class="rep__warn">Cobra {{ formatMoney(f.cobraDeMasPorPeriodo) }} de más cada período.</p>
              <p class="rep__subs">
                <a v-for="s in f.suscripciones" :key="s.id" :href="s.url" target="_blank" rel="noopener" class="rep__link">
                  {{ s.id }} ({{ s.estado }}) <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true" />
                </a>
              </p>
            </li>
          </ul>
        </template>
      </div>
    </BaseCard>
  </div>
</template>

<style scoped lang="scss">
.rep,
.rep__body {
  @include flex-col($sp-4);
}

.rep__body > :first-child {
  align-self: flex-start;
}

.rep__muted {
  font-size: $fs-xs;
  color: $text-secondary;
  overflow-wrap: anywhere;
}

.rep__error {
  font-size: $fs-sm;
  color: $alert-error;
}

.rep__warn {
  font-size: $fs-xs;
  font-weight: 700;
  color: $alert-error;
}

.rep__list {
  @include flex-col($sp-2);

  li {
    @include flex-col($sp-1);
    padding: $sp-3;
    border-radius: $radius-sm;
    border: 1px solid $border-color;
    font-size: $fs-sm;
    overflow-wrap: anywhere;
  }
}

.rep__subs {
  @include flex(row, flex-start, center, $sp-3);
  flex-wrap: wrap;
}

.rep__link {
  font-size: $fs-xs;
  font-weight: 600;
  color: $primary;
  overflow-wrap: anywhere;

  &:focus-visible {
    @include focus-ring;
  }
}
</style>
