<script setup lang="ts">
import { ref, watch } from 'vue'
import { BaseModal, BaseSearchInput, BaseSkeleton } from '@/components/base'
import api from '@/services/api.service'
import { apiErrorMessage } from '@/stores/clients'
import { useFormat } from '@/composables/useFormat'
import type { Client } from '@/types'

/** Buscador de clientes activos para asignarles un cargo de Stripe. */
const props = defineProps<{ modelValue: boolean; initialQuery?: string }>()
const emit = defineEmits<{ 'update:modelValue': [value: boolean]; pick: [client: Client] }>()

const { formatMoney } = useFormat()
const q = ref('')
const items = ref<Client[]>([])
const loading = ref(false)
const error = ref<string | null>(null)
let seq = 0

async function search(value = q.value) {
  const mine = ++seq
  loading.value = true
  error.value = null
  try {
    const r = await api.listClients({ q: value.trim() || undefined, archived: false, limit: 8 })
    if (mine === seq) items.value = r.items
  } catch (e) {
    if (mine === seq) error.value = apiErrorMessage(e, 'No se pudo buscar clientes')
  } finally {
    if (mine === seq) loading.value = false
  }
}

watch(
  () => props.modelValue,
  (open) => {
    if (!open) return
    q.value = props.initialQuery || ''
    void search()
  },
)
</script>

<template>
  <BaseModal
    :model-value="modelValue"
    title="Elegir otro cliente"
    icon="fa-solid fa-user-check"
    size="md"
    @update:model-value="emit('update:modelValue', $event)"
  >
    <div class="picker">
      <div role="search">
        <BaseSearchInput v-model="q" label="Cliente" placeholder="Nombre del negocio o del dueño" :loading="loading" autofocus @search="search" />
      </div>
      <BaseSkeleton v-if="loading && !items.length" height="48px" :count="4" />
      <p v-else-if="error" class="picker__error" role="alert">{{ error }}</p>
      <p v-else-if="!items.length" class="picker__empty" role="status">Ningún cliente con ese nombre.</p>
      <ul v-else class="picker__list">
        <li v-for="c in items" :key="c._id">
          <button type="button" class="picker__item" @click="emit('pick', c)">
            <span class="picker__name">{{ c.name }}</span>
            <span class="picker__meta">{{ c.contactName || c.contactEmail || '' }} · {{ formatMoney(c.amount) }}</span>
          </button>
        </li>
      </ul>
    </div>
  </BaseModal>
</template>

<style scoped lang="scss">
.picker,
.picker__list {
  @include flex-col($sp-2);
}

.picker__item {
  @include flex-col(2px);
  align-items: flex-start;
  width: 100%;
  min-height: 48px;
  padding: $sp-2 $sp-3;
  border-radius: $radius-sm;
  border: 1px solid $border-color;
  background: transparent;
  text-align: left;
  cursor: pointer;

  &:hover {
    border-color: $primary;
  }

  &:focus-visible {
    @include focus-ring;
  }
}

.picker__name {
  font-weight: 700;
  color: $primary-dark;
}

.picker__meta,
.picker__empty {
  font-size: $fs-xs;
  color: $text-secondary;
}

.picker__error {
  font-size: $fs-sm;
  color: $alert-error;
}
</style>
