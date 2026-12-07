<script setup lang="ts">
import { BaseButton, BaseModal } from '@/components/base'
import { useFormat } from '@/composables/useFormat'

export interface PagoPrevio {
  id: string
  monto: number
  fecha: string
  metodo: string
  referencia: string | null
}

/**
 * El cobro ya está pagado: se muestra lo ya pagado y la persona decide. Nada se
 * aplica al mes siguiente ni queda como saldo a favor sin que lo elija.
 */
defineProps<{ modelValue: boolean; mensaje: string; pagos: PagoPrevio[]; loading?: boolean }>()
const emit = defineEmits<{
  'update:modelValue': [value: boolean]
  choose: [destino: 'mes_siguiente' | 'saldo_a_favor']
}>()

const { formatMoney, formatDateShort } = useFormat()
</script>

<template>
  <BaseModal
    :model-value="modelValue"
    title="¿Cobro duplicado?"
    icon="fa-solid fa-triangle-exclamation"
    size="md"
    layer="top"
    @update:model-value="emit('update:modelValue', $event)"
  >
    <div class="exceso">
      <p class="exceso__msg">{{ mensaje }}</p>
      <div v-if="pagos.length">
        <p class="exceso__label">Ya pagado</p>
        <ul class="exceso__list">
          <li v-for="p in pagos" :key="p.id">
            <strong>{{ formatMoney(p.monto) }}</strong>
            <span>{{ formatDateShort(p.fecha) }} · {{ p.metodo }}</span>
            <span v-if="p.referencia" class="exceso__ref">{{ p.referencia }}</span>
          </li>
        </ul>
      </div>
      <p class="exceso__hint">Si es el mismo dinero, cancela: no se registra nada.</p>
    </div>

    <template #footer>
      <BaseButton variant="ghost" icon="fa-solid fa-xmark" @click="emit('update:modelValue', false)">
        Cancelar, es duplicado
      </BaseButton>
      <BaseButton variant="outline" :loading="loading" @click="emit('choose', 'saldo_a_favor')">
        Es otro pago: saldo a favor
      </BaseButton>
      <BaseButton icon="fa-solid fa-forward" :loading="loading" @click="emit('choose', 'mes_siguiente')">
        Aplicar al mes siguiente
      </BaseButton>
    </template>
  </BaseModal>
</template>

<style scoped lang="scss">
.exceso {
  @include flex-col($sp-3);
}

.exceso__msg {
  font-size: $fs-sm;
  line-height: 1.5;
}

.exceso__label {
  @include label-text;
  margin-bottom: $sp-2;
}

.exceso__list {
  @include flex-col($sp-2);

  li {
    @include flex(row, flex-start, baseline, $sp-2);
    flex-wrap: wrap;
    padding: $sp-2 $sp-3;
    border-radius: $radius-sm;
    background: $surface-alt;
    font-size: $fs-sm;
  }
}

.exceso__ref {
  font-size: $fs-xs;
  color: $text-secondary;
  overflow-wrap: anywhere;
}

.exceso__hint {
  font-size: $fs-xs;
  color: $text-secondary;
}
</style>
