<script setup lang="ts">
import { computed } from 'vue'
import { BaseBadge, BaseButton } from '@/components/base'
import type { BadgeVariant } from '@/components/base'
import { useFormat } from '@/composables/useFormat'
import type { StripeCargo, StripePerfil, StripeSuscripcion } from '@/types'

/**
 * Un perfil de Stripe: suscripción, próximo cobro y últimos cargos marcando si ya
 * están en Finanzas. Con `pickable`, los cargos libres se pueden elegir.
 */
const props = withDefaults(
  defineProps<{ perfil: StripePerfil; pickable?: boolean; selectedChargeId?: string | null }>(),
  { pickable: false, selectedChargeId: null },
)
const emit = defineEmits<{ pick: [cargo: StripeCargo] }>()

const { formatMoney, formatDateShort } = useFormat()

const SUB_ESTADO: Record<string, { label: string; variant: BadgeVariant }> = {
  active: { label: 'Activa', variant: 'success' },
  trialing: { label: 'En prueba', variant: 'info' },
  past_due: { label: 'Pago fallido', variant: 'danger' },
  unpaid: { label: 'Sin pagar', variant: 'danger' },
  canceled: { label: 'Cancelada', variant: 'neutral' },
  incomplete: { label: 'Incompleta', variant: 'warning' },
}

const suscripciones = computed(() =>
  props.perfil.suscripciones.filter((s) => s.estado !== 'canceled' && s.estado !== 'incomplete_expired'),
)

function subLine(s: StripeSuscripcion) {
  const cada = s.intervalo === 'month' ? '/mes' : s.intervalo === 'year' ? '/año' : ''
  return `${s.producto} · ${formatMoney(s.monto)}${cada}`
}

function libre(c: StripeCargo) {
  return c.estado === 'succeeded' && !c.reembolsado && !c.aplicado
}

function cargoEstado(c: StripeCargo): { label: string; variant: BadgeVariant } {
  if (c.reembolsado) return { label: 'Reembolsado', variant: 'neutral' }
  if (c.estado !== 'succeeded') return { label: c.estado === 'failed' ? 'Falló' : c.estado, variant: 'danger' }
  if (c.aplicado?.tipo === 'pago') return { label: `Aplicado · ${c.aplicado.cliente} ${c.aplicado.periodo}`, variant: 'success' }
  if (c.aplicado?.tipo === 'crm') return { label: `Recarga CRM · ${c.aplicado.cliente}`, variant: 'info' }
  return { label: 'Sin registrar', variant: 'warning' }
}
</script>

<template>
  <article class="perfil">
    <header class="perfil__head">
      <div class="perfil__who">
        <p class="perfil__name">{{ perfil.nombre }}</p>
        <p class="perfil__mail">{{ perfil.email || 'Sin correo' }}</p>
      </div>
      <div class="perfil__actions">
        <slot name="actions" />
        <a :href="perfil.stripeUrl" target="_blank" rel="noopener" class="perfil__link">
          Ver en Stripe <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true" />
        </a>
      </div>
    </header>

    <p v-if="perfil.vinculado" class="perfil__linked">
      <i class="fa-solid fa-link" aria-hidden="true" /> Vinculado a <strong>{{ perfil.vinculado.nombre }}</strong>
    </p>
    <p v-if="perfil.aviso" class="perfil__warn" role="status">{{ perfil.aviso }}</p>

    <ul v-if="suscripciones.length" class="perfil__subs" aria-label="Suscripciones">
      <li v-for="s in suscripciones" :key="s.id">
        <BaseBadge size="sm" :variant="SUB_ESTADO[s.estado]?.variant ?? 'neutral'" :label="SUB_ESTADO[s.estado]?.label ?? s.estado" />
        <span>{{ subLine(s) }}</span>
        <span v-if="s.proximoCobro" class="perfil__muted">Próximo cobro {{ formatDateShort(s.proximoCobro) }}</span>
        <span v-if="s.tarjeta" class="perfil__muted">{{ s.tarjeta.marca.toUpperCase() }} •••• {{ s.tarjeta.ultimos4 }}</span>
      </li>
    </ul>
    <p v-else class="perfil__muted">Sin suscripción activa.</p>

    <ul v-if="perfil.cargos.length" class="perfil__charges" aria-label="Últimos cargos">
      <li
        v-for="c in perfil.cargos"
        :key="c.id"
        class="charge"
        :class="{ 'charge--on': selectedChargeId === c.id }"
      >
        <div class="charge__main">
          <strong>{{ formatMoney(c.monto) }}</strong>
          <span class="perfil__muted">{{ formatDateShort(c.fecha) }}</span>
          <span v-if="c.descripcion" class="charge__desc">{{ c.descripcion }}</span>
        </div>
        <div class="charge__side">
          <BaseBadge size="sm" :variant="cargoEstado(c).variant" :label="cargoEstado(c).label" />
          <BaseButton
            v-if="pickable && libre(c)"
            size="sm"
            :variant="selectedChargeId === c.id ? 'success' : 'outline'"
            :icon="selectedChargeId === c.id ? 'fa-solid fa-check' : ''"
            :aria-pressed="selectedChargeId === c.id"
            @click="emit('pick', c)"
          >
            {{ selectedChargeId === c.id ? 'Elegido' : 'Usar este pago' }}
          </BaseButton>
        </div>
      </li>
    </ul>
    <p v-else class="perfil__muted">Sin cargos recientes.</p>
  </article>
</template>

<style scoped lang="scss">
.perfil {
  @include card($sp-4);
  @include flex-col($sp-3);
}

.perfil__head {
  @include flex-between(flex-start, $sp-3);
  flex-wrap: wrap;
}

.perfil__name {
  font-weight: 700;
  color: $primary-dark;
}

.perfil__mail,
.perfil__muted {
  font-size: $fs-xs;
  color: $text-secondary;
  overflow-wrap: anywhere;
}

.perfil__actions {
  @include flex(row, flex-end, center, $sp-2);
  flex-wrap: wrap;
}

.perfil__link {
  @include flex(row, flex-start, center, $sp-1);
  min-height: 32px;
  font-size: $fs-xs;
  font-weight: 600;
  color: $primary;

  &:focus-visible {
    @include focus-ring;
  }
}

.perfil__linked {
  font-size: $fs-xs;
  color: $alert-success;
}

.perfil__warn {
  font-size: $fs-xs;
  color: $alert-warning;
}

.perfil__subs {
  @include flex-col($sp-2);

  li {
    @include flex(row, flex-start, center, $sp-2);
    flex-wrap: wrap;
    font-size: $fs-sm;
  }
}

.perfil__charges {
  @include flex-col($sp-2);
}

.charge {
  @include flex-between(center, $sp-2);
  flex-wrap: wrap;
  padding: $sp-2 $sp-3;
  border-radius: $radius-sm;
  border: 1px solid $border-color;

  &--on {
    border-color: $alert-success;
    background: $alert-success-bg;
  }
}

.charge__main {
  @include flex(row, flex-start, baseline, $sp-2);
  flex-wrap: wrap;
  min-width: 0;
}

.charge__desc {
  font-size: $fs-xs;
  color: $text-secondary;
  @include truncate;
  max-width: 28ch;
}

.charge__side {
  @include flex(row, flex-end, center, $sp-2);
  flex-wrap: wrap;
}
</style>
