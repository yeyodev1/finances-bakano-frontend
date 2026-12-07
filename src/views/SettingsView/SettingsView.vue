<script setup lang="ts">
import { computed, ref } from 'vue'
import { BaseTabs } from '@/components/base'
import NotificationsTab from './NotificationsTab.vue'
import BrandTab from './BrandTab.vue'
import SoundTab from './SoundTab.vue'
import StripeReportsTab from './StripeReportsTab.vue'
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()

const tab = ref('notifications')

const tabs = computed(() => [
  { value: 'notifications', label: 'Notificaciones', icon: 'fa-solid fa-bell' },
  { value: 'brand', label: 'Marca', icon: 'fa-solid fa-palette' },
  { value: 'sound', label: 'Sonidos', icon: 'fa-solid fa-volume-high' },
  // Los reportes los ve quien cobra (el backend vuelve a verificarlo).
  ...(userStore.isStaff ? [{ value: 'stripe', label: 'Revisión Stripe', icon: 'fa-brands fa-stripe-s' }] : []),
])
</script>

<template>
  <div class="settings">
    <header class="settings__header">
      <h1><i class="fa-solid fa-gear" aria-hidden="true" /> Ajustes</h1>
      <p>Configura los correos automáticos y la identidad de la aplicación</p>
    </header>

    <BaseTabs v-model="tab" :tabs="tabs" />

    <Transition name="fade-slide" mode="out-in">
      <NotificationsTab v-if="tab === 'notifications'" key="notifications" />
      <SoundTab v-else-if="tab === 'sound'" key="sound" />
      <StripeReportsTab v-else-if="tab === 'stripe'" key="stripe" />
      <BrandTab v-else key="brand" />
    </Transition>
  </div>
</template>

<style scoped lang="scss">
.settings {
  @include flex-col($sp-5);
  padding-bottom: $sp-10;
}

.settings__header {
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
</style>
