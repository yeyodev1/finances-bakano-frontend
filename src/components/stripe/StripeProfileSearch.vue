<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { BaseButton, BaseEmptyState, BaseSearchInput, BaseSkeleton } from '@/components/base'
import StripeProfileCard from './StripeProfileCard.vue'
import api from '@/services/api.service'
import { apiErrorMessage } from '@/stores/clients'
import type { StripeBusqueda, StripeCargo, StripePerfil } from '@/types'

/** Buscador de perfiles de Stripe por correo, nombre o id de cargo (ch_...). */
const props = withDefaults(
  defineProps<{ initialQuery?: string; pickable?: boolean; selectedChargeId?: string | null }>(),
  { initialQuery: '', pickable: false, selectedChargeId: null },
)
const emit = defineEmits<{ pick: [cargo: StripeCargo, perfil: StripePerfil] }>()
defineSlots<{ actions?: (props: { perfil: StripePerfil }) => unknown }>()

const q = ref(props.initialQuery)
const result = ref<StripeBusqueda | null>(null)
const loading = ref(false)
const error = ref<string | null>(null)
let seq = 0

async function search(value = q.value) {
  const term = value.trim()
  if (term.length < 3) {
    result.value = null
    return
  }
  const mine = ++seq
  loading.value = true
  error.value = null
  try {
    const r = await api.stripeBuscar(term)
    if (mine === seq) result.value = r
  } catch (e) {
    if (mine === seq) error.value = apiErrorMessage(e, 'No se pudo buscar en Stripe')
  } finally {
    if (mine === seq) loading.value = false
  }
}

onMounted(() => {
  if (q.value) void search()
})

defineExpose({ search })
</script>

<template>
  <div class="ss">
    <div role="search">
      <BaseSearchInput
        v-model="q"
        label="Buscar en Stripe"
        placeholder="Correo, nombre o id del cargo (ch_…)"
        :loading="loading"
        :debounce="500"
        @search="search"
      />
    </div>

    <div v-if="loading && !result" class="ss__list" aria-busy="true">
      <BaseSkeleton v-for="n in 2" :key="n" height="150px" radius="12px" />
    </div>

    <div v-else-if="error" class="ss__error" role="alert">
      <span>{{ error }}</span>
      <BaseButton size="sm" variant="ghost" @click="search()">Reintentar</BaseButton>
    </div>

    <p v-else-if="!result" class="ss__hint">Escribe al menos 3 letras.</p>

    <BaseEmptyState
      v-else-if="!result.perfiles.length"
      size="sm"
      icon="fa-brands fa-stripe-s"
      title="Sin perfiles"
      message="Prueba con otro correo, el nombre de la tarjeta o el id del cargo."
    />

    <div v-else class="ss__list" :aria-busy="loading">
      <StripeProfileCard
        v-for="perfil in result.perfiles"
        :key="perfil.id"
        :perfil="perfil"
        :pickable="pickable"
        :selected-charge-id="selectedChargeId"
        @pick="emit('pick', $event, perfil)"
      >
        <template #actions><slot name="actions" :perfil="perfil" /></template>
      </StripeProfileCard>
    </div>
  </div>
</template>

<style scoped lang="scss">
.ss,
.ss__list {
  @include flex-col($sp-3);
}

.ss__hint {
  font-size: $fs-xs;
  color: $text-secondary;
}

.ss__error {
  @include flex(row, flex-start, center, $sp-3);
  flex-wrap: wrap;
  padding: $sp-3 $sp-4;
  border-radius: $radius-sm;
  background: $alert-error-bg;
  color: $alert-error;
  font-size: $fs-sm;
}
</style>
