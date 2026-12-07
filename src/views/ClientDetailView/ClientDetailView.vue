<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { BaseButton, BaseEmptyState, BaseSkeleton, BaseTabs } from '@/components/base'
import ClientDetailHeader from './ClientDetailHeader.vue'
import ClientInvoicesTab from './ClientInvoicesTab.vue'
import ClientPaymentsTab from './ClientPaymentsTab.vue'
import ClientInfoTab from './ClientInfoTab.vue'
import ClientLifecycleTab from './ClientLifecycleTab.vue'
import ClientStripeTab from './ClientStripeTab.vue'
import ClientReactivateModal from './ClientReactivateModal.vue'
import ClientBackfillModal from './ClientBackfillModal.vue'
import ClientFormModal from '../ClientsView/ClientFormModal.vue'
import ClientWorkspaceModal from '../ClientsView/ClientWorkspaceModal.vue'
import ClientArchiveModal from '../ClientsView/ClientArchiveModal.vue'
import AccessGrantModal from '@/components/access/AccessGrantModal.vue'
import InvoicePickerModal from '../PaymentsView/InvoicePickerModal.vue'
import PaymentModal from '../CollectionsView/PaymentModal.vue'
import type { Invoice } from '@/types'
import { useToast } from '@/composables/useToast'
import { useConfirm } from '@/composables/useConfirm'
import { apiErrorMessage, useClientsStore } from '@/stores/clients'
import { useWorkspacesStore } from '@/stores/workspaces'

const route = useRoute()
const router = useRouter()
const store = useClientsStore()
const workspaces = useWorkspacesStore()
const toast = useToast()
const { confirm } = useConfirm()

const clientId = computed(() => String(route.params.id || ''))
const client = computed(() => store.current)

const tab = ref('invoices')
const formOpen = ref(false)
const workspaceOpen = ref(false)
const backfillOpen = ref(false)
const archiveOpen = ref(false)
const reactivateOpen = ref(false)
const grantOpen = ref(false)
const notFound = ref(false)

// Registrar pago desde la ficha: se elige el cobro del cliente y se paga.
const pickerOpen = ref(false)
const payOpen = ref(false)
const payTarget = ref<Invoice | null>(null)
// La pestaña de cobros se vuelve a montar para que muestre el pago nuevo.
const tabKey = ref(0)

function onPicked(invoice: Invoice) {
  payTarget.value = invoice
  payOpen.value = true
}

async function onPaid() {
  payTarget.value = null
  tabKey.value += 1
  await load()
}

const tabs = computed(() => [
  { value: 'invoices', label: 'Cobros', icon: 'fa-solid fa-file-invoice-dollar' },
  { value: 'payments', label: 'Pagos', icon: 'fa-solid fa-receipt' },
  {
    value: 'lifecycle',
    label: 'Historial',
    icon: 'fa-solid fa-timeline',
    badge: client.value?.lifecycleHistory?.length || undefined,
  },
  { value: 'stripe', label: 'Stripe y CRM', icon: 'fa-brands fa-stripe-s' },
  { value: 'info', label: 'Información', icon: 'fa-solid fa-circle-info' },
])

/** Cobra por Stripe pero sin perfil: el webhook no sabe de quién son sus pagos. */
const stripeSinPerfil = computed(
  () =>
    client.value?.paymentMethod === 'stripe' &&
    !client.value.stripeCustomerId &&
    !client.value.stripeCustomerIds?.length,
)

async function load() {
  notFound.value = false
  try {
    await store.fetchOne(clientId.value)
  } catch (error) {
    notFound.value = true
    toast.error('No se pudo cargar el cliente', apiErrorMessage(error))
  }
}

onMounted(load)

function back() {
  router.push({ name: 'Clients' })
}

async function toggle() {
  const current = client.value
  if (!current) return
  const deactivating = current.isActive
  const ok = await confirm({
    title: deactivating ? 'Desactivar cliente' : 'Activar cliente',
    message: deactivating
      ? `${current.name} dejará de generar cobros nuevos.`
      : `${current.name} volverá a generar cobros automáticamente.`,
    confirmLabel: deactivating ? 'Desactivar' : 'Activar',
    variant: deactivating ? 'danger' : 'primary',
  })
  if (!ok) return

  try {
    await store.toggle(current._id, !current.isActive)
    toast.success(deactivating ? 'Cliente desactivado' : 'Cliente activado', current.name)
  } catch (error) {
    toast.error('No se pudo cambiar el estado', apiErrorMessage(error))
  }
}

async function grantAccess(payload: { reason: string; until: string | null }) {
  const current = client.value
  if (!current) return
  try {
    await workspaces.grantAccess(current._id, payload)
    toast.warning(
      'Acceso abierto por excepción',
      `${current.name} mantiene su espacio abierto aunque debería estar cerrado.`,
    )
    grantOpen.value = false
    await load()
  } catch (error) {
    toast.error('No se pudo abrir el acceso', apiErrorMessage(error))
  }
}

async function revokeAccess() {
  const current = client.value
  if (!current) return
  const ok = await confirm({
    title: 'Cerrar acceso',
    message: `${current.name} volverá a quedar cerrado en la plataforma de métricas.`,
    confirmLabel: 'Cerrar acceso',
    variant: 'danger',
    icon: 'fa-solid fa-lock',
  })
  if (!ok) return

  try {
    await workspaces.revokeAccess(current._id, true)
    toast.success('Acceso cerrado', `${current.name} quedó cerrado nuevamente.`)
    await load()
  } catch (error) {
    toast.error('No se pudo cerrar el acceso', apiErrorMessage(error))
  }
}
</script>

<template>
  <div class="detail">
    <div v-if="store.loading && !client" class="detail__skeleton">
      <BaseSkeleton height="220px" />
      <BaseSkeleton height="52px" />
      <BaseSkeleton height="320px" />
    </div>

    <BaseEmptyState
      v-else-if="notFound || !client"
      icon="fa-solid fa-user-slash"
      title="Cliente no encontrado"
      message="El cliente que buscas no existe o fue eliminado."
    />

    <template v-else>
      <ClientDetailHeader
        :client="client"
        @back="back"
        @edit="formOpen = true"
        @toggle="toggle"
        @link="workspaceOpen = true"
        @backfill="backfillOpen = true"
        @archive="archiveOpen = true"
        @reactivate="reactivateOpen = true"
        @grant="grantOpen = true"
        @revoke="revokeAccess"
        @pay="pickerOpen = true"
      />

      <div v-if="stripeSinPerfil" class="detail__warn" role="alert">
        <i class="fa-solid fa-triangle-exclamation" aria-hidden="true" />
        <span>Sus pagos de Stripe no se registran solos: vincúlalo.</span>
        <BaseButton size="sm" icon="fa-solid fa-link" @click="tab = 'stripe'">Vincular perfil de Stripe</BaseButton>
      </div>

      <BaseTabs v-model="tab" :tabs="tabs" />

      <Transition name="fade-slide" mode="out-in">
        <ClientInvoicesTab
          v-if="tab === 'invoices'"
          :key="`inv-${clientId}-${tabKey}`"
          :client-id="clientId"
          :client-name="client.name"
          @paid="load"
        />
        <ClientPaymentsTab v-else-if="tab === 'payments'" :key="`pay-${clientId}-${tabKey}`" :client-id="clientId" />
        <ClientLifecycleTab
          v-else-if="tab === 'lifecycle'"
          :key="`life-${clientId}`"
          :client="client"
          @refresh="load"
        />
        <ClientStripeTab v-else-if="tab === 'stripe'" :key="`stripe-${clientId}`" :client="client" @changed="load" />
        <ClientInfoTab v-else :key="`info-${clientId}`" :client="client" />
      </Transition>

      <InvoicePickerModal
        v-model="pickerOpen"
        :client-id="clientId"
        :client-name="client.name"
        @picked="onPicked"
        @settled="onPaid"
      />
      <PaymentModal v-model="payOpen" :invoice="payTarget" @registered="onPaid" />
      <ClientFormModal v-model="formOpen" :client="client" @saved="load" />
      <ClientWorkspaceModal v-model="workspaceOpen" :client="client" @saved="load" />
      <ClientBackfillModal v-model="backfillOpen" :client="client" @done="load" />
      <ClientArchiveModal v-model="archiveOpen" :client="client" @archived="load" />
      <ClientReactivateModal v-model="reactivateOpen" :client="client" @done="load" />
      <AccessGrantModal
        v-model="grantOpen"
        :client-name="client.name"
        :workspace-name="client.workspaceName || ''"
        :overdue-amount="client.overdueAmount ?? 0"
        :max-days-overdue="client.maxDaysOverdue ?? 0"
        :loading="workspaces.working"
        @confirm="grantAccess"
      />
    </template>
  </div>
</template>

<style scoped lang="scss">
.detail {
  @include flex-col($sp-5);
  padding-bottom: $sp-10;
}

.detail__warn {
  @include flex(row, flex-start, center, $sp-3);
  flex-wrap: wrap;
  padding: $sp-3 $sp-4;
  border-radius: $radius-sm;
  background: $alert-warning-bg;
  border: 1px solid rgba($alert-warning, 0.35);
  color: $primary-dark;
  font-size: $fs-sm;
  font-weight: 600;

  i {
    color: $alert-warning;
  }
}

.detail__skeleton {
  @include flex-col($sp-4);
}
</style>
