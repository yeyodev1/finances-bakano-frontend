<script setup lang="ts">
import { computed, reactive, ref, watch } from 'vue'
import {
  BaseButton,
  BaseCurrencyInput,
  BaseDatePicker,
  BaseDayPicker,
  BaseInput,
  BaseModal,
  BaseMonthPicker,
  BaseSelect,
  BaseSwitch,
  BaseTextarea,
} from '@/components/base'
import ClientCategoryPicker from './ClientCategoryPicker.vue'
import ClientSplitsEditor from './ClientSplitsEditor.vue'
import ClientTagsInput from './ClientTagsInput.vue'
import ClientBackfillPanel from './ClientBackfillPanel.vue'
import StripeProfileSearch from '@/components/stripe/StripeProfileSearch.vue'
import { useUserStore } from '@/stores/user'
import api from '@/services/api.service'
import { currentPeriod } from '@/stores/dashboard'
import { useToast } from '@/composables/useToast'
import { useFormat } from '@/composables/useFormat'
import { PAYMENT_METHOD_OPTIONS, SERVICE_OPTIONS, apiErrorMessage, useClientsStore } from '@/stores/clients'
import type {
  BillingType,
  Client,
  ClientService,
  ClientSplit,
  PaymentMethod,
  PrimerPago,
  PrimerPagoMetodo,
  StripeBandejaItem,
  StripeCargo,
  StripePerfil,
} from '@/types'

/** `fromCharge`: se abre desde la bandeja de Stripe con ese cargo como primer pago. */
const props = defineProps<{ modelValue: boolean; client: Client | null; fromCharge?: StripeBandejaItem | null }>()
const emit = defineEmits<{ 'update:modelValue': [value: boolean]; saved: [client: Client] }>()

const store = useClientsStore()
const userStore = useUserStore()
const toast = useToast()
const { toISODate, formatMoney, formatDateShort } = useFormat()

/**
 * Regla acordada con ventas: en Clientes solo se agrega el cliente, cuánto paga
 * y qué día. No registra ninguna venta ni cobro (eso va en Ventas) y no asume
 * que sea mensual: el vendedor elige cada cuánto paga.
 */
const CADENCE_OPTIONS: Array<{ value: BillingType; label: string; description: string; icon: string }> = [
  {
    value: 'monthly',
    label: 'Cada mes',
    description: 'Se le genera un cobro cada mes',
    icon: 'fa-solid fa-calendar-days',
  },
  {
    value: 'special',
    label: 'Una sola vez / a convenir',
    description: 'Sin cobro mensual automático',
    icon: 'fa-solid fa-star',
  },
  {
    value: 'no_charge',
    label: 'No paga',
    description: 'Cortesía o canje',
    icon: 'fa-solid fa-ban',
  },
]

interface FormState {
  name: string
  legalName: string
  contactName: string
  contactEmail: string
  contactPhone: string
  amount: number
  issueDay: number | null
  collectionDay: number | null
  collectionDayLabel: string
  paymentMethod: PaymentMethod
  /** Sin valor por defecto: el vendedor elige cada cuánto paga, no se asume mensual. */
  billingType: BillingType | null
  service: ClientService | null
  categoryId: string | null
  splits: ClientSplit[]
  notes: string
  tags: string[]
  autoDeactivate: boolean
  graceDays: number | null
  startDate: string
  billingStartPeriod: string
}

function blank(): FormState {
  return {
    name: '',
    legalName: '',
    contactName: '',
    contactEmail: '',
    contactPhone: '',
    amount: 0,
    issueDay: null,
    collectionDay: null,
    collectionDayLabel: '',
    paymentMethod: 'transferencia',
    billingType: null,
    service: null,
    categoryId: null,
    splits: [],
    notes: '',
    tags: [],
    autoDeactivate: true,
    graceDays: null,
    startDate: toISODate(new Date()) || '',
    billingStartPeriod: '',
  }
}

// ── ¿Cómo pagó? (obligatorio al crear: ningún cliente sin primer pago) ──
type PagoTipo = PrimerPago['tipo']

const PAGO_OPTIONS: Array<{ value: PagoTipo; label: string; description: string; icon: string; superadmin?: boolean }> = [
  { value: 'stripe', label: 'Stripe', description: 'Pagó con tarjeta: elige el cargo', icon: 'fa-brands fa-stripe-s' },
  { value: 'manual', label: 'Ya pagó', description: 'Transferencia, efectivo o cheque', icon: 'fa-solid fa-money-bill-transfer' },
  { value: 'acuerdo', label: 'Acuerdo', description: 'Paga en una fecha acordada', icon: 'fa-solid fa-handshake' },
  { value: 'cortesia', label: 'Cortesía', description: 'Sin pago (solo superadmin)', icon: 'fa-solid fa-gift', superadmin: true },
]

const MANUAL_METHOD_OPTIONS = PAYMENT_METHOD_OPTIONS.filter((o) => !['stripe', 'no_paga'].includes(String(o.value)))

interface PagoState {
  tipo: PagoTipo | null
  cargo: { id: string; monto: number; fecha: string } | null
  monto: number
  fecha: string
  metodo: PrimerPagoMetodo
  referencia: string
  motivo: string
}

const today = () => toISODate(new Date()) || ''
const blankPago = (): PagoState => ({
  tipo: null,
  cargo: null,
  monto: 0,
  fecha: today(),
  metodo: 'transferencia',
  referencia: '',
  motivo: '',
})
const pago = reactive<PagoState>(blankPago())
const pagoOptions = computed(() => PAGO_OPTIONS.filter((o) => !o.superadmin || userStore.isSuperadmin))
/** Lo que se busca en Stripe al abrir el paso: correo, dueño o negocio. */
const stripeQuery = computed(() => form.contactEmail.trim() || form.contactName.trim() || form.name.trim())

function pickPago(tipo: PagoTipo) {
  pago.tipo = tipo
  delete errors.pago
  if ((tipo === 'manual' || tipo === 'acuerdo') && !pago.monto) pago.monto = Number(form.amount) || 0
}

/** Día del mes (hora local) de una fecha ISO. */
const dayOf = (iso: string) => new Date(iso).getDate()

function pickCharge(cargo: { id: string; monto: number; fecha: string }, diaCobro?: number | null) {
  pago.cargo = { id: cargo.id, monto: cargo.monto, fecha: cargo.fecha }
  form.amount = cargo.monto
  form.collectionDay = diaCobro ?? dayOf(cargo.fecha)
  form.paymentMethod = 'stripe'
  delete errors.pago
}

function onStripePick(cargo: StripeCargo, perfil: StripePerfil) {
  const sub = perfil.suscripciones.find((s) => ['active', 'trialing', 'past_due'].includes(s.estado))
  pickCharge(cargo, sub?.diaCobro)
  if (!form.contactEmail && perfil.email) form.contactEmail = perfil.email
  if (!form.contactName && perfil.nombre) form.contactName = perfil.nombre
}

function primerPago(): PrimerPago | undefined {
  if (pago.tipo === 'stripe' && pago.cargo) return { tipo: 'stripe', stripeChargeId: pago.cargo.id }
  if (pago.tipo === 'manual')
    return {
      tipo: 'manual',
      monto: Number(pago.monto),
      fecha: pago.fecha,
      metodo: pago.metodo,
      referencia: pago.referencia.trim() || undefined,
    }
  if (pago.tipo === 'acuerdo') return { tipo: 'acuerdo', fecha: pago.fecha, monto: Number(pago.monto) }
  if (pago.tipo === 'cortesia') return { tipo: 'cortesia', motivo: pago.motivo.trim() }
  return undefined
}

function validatePago() {
  if (!pago.tipo) return 'Elige cómo pagó. Sin esto no se puede guardar.'
  if (pago.tipo === 'stripe' && !pago.cargo) return 'Elige el cargo de Stripe con el que pagó.'
  if (pago.tipo === 'manual' || pago.tipo === 'acuerdo') {
    if (Number(pago.monto) <= 0) return 'Indica el monto.'
    if (!pago.fecha) return 'Indica la fecha.'
  }
  if (pago.tipo === 'manual') {
    if (pago.fecha > today()) return 'La fecha del pago no puede ser futura.'
    if (isMonthly.value && Number(form.amount) > 0 && Number(pago.monto) > Number(form.amount) + 0.009)
      return 'El primer pago es mayor que la mensualidad: registra aquí la mensualidad y el resto como pago aparte.'
  }
  if (pago.tipo === 'cortesia' && pago.motivo.trim().length < 3) return 'Di por qué es cortesía.'
  return ''
}

const form = reactive<FormState>(blank())
const errors = reactive<Record<string, string>>({})
const generateBackfill = ref(false)
const markPaidUntil = ref<string | null>(null)
/** Al crear, lo secundario va plegado. Al editar se ve todo. */
const showMore = ref(false)

const isEdit = computed(() => !!props.client)
const title = computed(() => (isEdit.value ? 'Editar cliente' : 'Cerré un cliente 🎉'))
const isMonthly = computed(() => form.billingType === 'monthly')
const paysSomething = computed(() => form.billingType !== null && form.billingType !== 'no_charge')

const startsInPast = computed(() => {
  if (!form.startDate) return false
  const now = new Date()
  const firstOfMonth = new Date(now.getFullYear(), now.getMonth(), 1)
  const start = new Date(`${form.startDate}T00:00:00`)
  return !Number.isNaN(start.getTime()) && start < firstOfMonth
})

watch(
  () => [props.modelValue, props.client] as const,
  ([open, client]) => {
    if (!open) return
    Object.assign(form, blank())
    Object.assign(pago, blankPago())
    generateBackfill.value = false
    markPaidUntil.value = null
    showMore.value = !!client
    Object.keys(errors).forEach((k) => delete errors[k])
    const charge = props.fromCharge
    if (!client && charge) {
      form.contactName = charge.nombre || ''
      form.contactEmail = charge.email || ''
      showMore.value = Boolean(charge.email)
      pago.tipo = 'stripe'
      if (charge.monto !== null) pickCharge({ id: charge.chargeId, monto: charge.monto, fecha: charge.fecha })
    }
    if (!client) return
    Object.assign(form, {
      name: client.name,
      legalName: client.legalName || '',
      contactName: client.contactName || '',
      contactEmail: client.contactEmail || '',
      contactPhone: client.contactPhone || '',
      amount: client.amount,
      issueDay: client.issueDay ?? null,
      collectionDay: client.collectionDay ?? null,
      collectionDayLabel: client.collectionDayLabel || '',
      paymentMethod: client.paymentMethod,
      billingType: client.billingType,
      service: client.service ?? null,
      categoryId: client.categoryId ?? null,
      splits: (client.splits || []).map((s) => ({ ...s })),
      notes: client.notes || '',
      tags: [...(client.tags || [])],
      autoDeactivate: client.autoDeactivate,
      graceDays: client.graceDays ?? null,
      startDate: toISODate(client.startDate) || '',
      billingStartPeriod: client.billingStartPeriod || '',
    })
  },
  { immediate: true },
)

const serviceModel = computed<string | number | null>({
  get: () => form.service,
  set: (value) => {
    form.service = (value as ClientService) || null
    delete errors.service
  },
})

function pickCadence(value: BillingType) {
  form.billingType = value
  delete errors.billingType
}

function validate(): boolean {
  Object.keys(errors).forEach((k) => delete errors[k])
  if (!form.name.trim()) errors.name = 'El nombre es obligatorio'
  if (!form.service) errors.service = 'Elige qué servicio le damos'
  if (!form.billingType) errors.billingType = 'Elige cada cuánto paga'
  if (paysSomething.value && Number(form.amount) <= 0) errors.amount = 'Indica cuánto paga'
  if (isMonthly.value && !form.collectionDay && !form.collectionDayLabel.trim())
    errors.collectionDay = 'Indica qué día paga'
  if (form.contactEmail && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.contactEmail))
    errors.contactEmail = 'Email inválido'
  if (!form.startDate) errors.startDate = 'La fecha de inicio es obligatoria'
  if (!isEdit.value) {
    const pagoError = validatePago()
    if (pagoError) errors.pago = pagoError
  }
  return Object.keys(errors).length === 0
}

function payload(): Partial<Client> {
  return {
    name: form.name.trim(),
    legalName: form.legalName.trim() || undefined,
    contactName: form.contactName.trim() || undefined,
    contactEmail: form.contactEmail.trim() || undefined,
    contactPhone: form.contactPhone.trim() || undefined,
    amount: paysSomething.value ? Number(form.amount) : 0,
    issueDay: form.issueDay,
    collectionDay: form.collectionDay,
    collectionDayLabel: form.collectionDayLabel.trim() || undefined,
    paymentMethod: form.paymentMethod,
    billingType: form.billingType ?? 'monthly',
    service: form.service,
    categoryId: form.categoryId,
    splits: form.splits.map((s) => ({ label: s.label, amount: Number(s.amount), day: s.day ?? null })),
    notes: form.notes.trim() || undefined,
    tags: form.tags,
    autoDeactivate: form.autoDeactivate,
    graceDays: form.graceDays,
    startDate: form.startDate,
    billingStartPeriod: form.billingStartPeriod || null,
  }
}

async function submit() {
  if (!validate()) {
    toast.warning('Revisa el formulario', 'Hay campos obligatorios sin completar.')
    return
  }

  try {
    const saved = props.client
      ? await store.update(props.client._id, payload())
      : await store.create({ ...payload(), primerPago: primerPago(), origen: props.fromCharge ? 'stripe' : 'ui' })
    const alta = saved as Client & { primerPagoResultado?: string | null; stripeVinculado?: string | null }

    let extra = ''
    if (startsInPast.value && generateBackfill.value) {
      try {
        const result = await store.backfill(saved._id, form.startDate, markPaidUntil.value)
        extra = ` Se crearon ${result.created} cobros y se marcaron ${result.markedPaid} como pagados.`
      } catch (error) {
        toast.warning('Cliente guardado, pero el backfill falló', apiErrorMessage(error))
      }
    }

    // Cliente nuevo que paga cada mes: su cobro de este mes se crea ya, para
    // verlo en Cobros sin esperar al día 1. Si el backend enlazó una venta
    // abierta, sus cuotas ya son los cobros y no se duplica.
    const linked = Number((saved as Client & { linkedSales?: number }).linkedSales || 0)
    // Con acuerdo o cortesía el backend ya decidió qué cobro existe: no se crea otro.
    const ownCharge = pago.tipo === 'acuerdo' || pago.tipo === 'cortesia'
    if (!props.client && isMonthly.value && !linked && !extra && !ownCharge) {
      try {
        const result = await api.generateInvoices(currentPeriod(), false, [saved._id])
        if (result.created) extra = ' Ya está su cobro de este mes en Cobros del mes.'
      } catch (error) {
        toast.warning('Cliente guardado, pero no se creó su cobro', apiErrorMessage(error))
      }
    }
    if (alta.primerPagoResultado) extra += ` ${alta.primerPagoResultado}`
    if (alta.stripeVinculado) extra += ' Su perfil de Stripe quedó vinculado.'
    toast.success(
      props.client ? 'Cliente actualizado' : 'Cliente guardado',
      `${saved.name} se guardó.${extra}`,
    )
    emit('saved', saved)
    close()
  } catch (error) {
    toast.error('No se pudo guardar', apiErrorMessage(error))
  }
}

function close() {
  emit('update:modelValue', false)
}
</script>

<template>
  <BaseModal
    :model-value="modelValue"
    :title="title"
    :subtitle="isEdit ? '' : 'Negocio, dueño, qué le vendimos, cuánto paga y qué día. Nada más.'"
    icon="fa-solid fa-user-plus"
    size="lg"
    @update:model-value="emit('update:modelValue', $event)"
  >
    <form class="form" @submit.prevent="submit">
      <BaseInput
        v-model="form.name"
        label="Nombre del negocio"
        placeholder="Cómo se llama el negocio"
        :error="errors.name"
        required
      />

      <div class="grid">
        <BaseInput
          v-model="form.contactName"
          label="Nombre del cliente (dueño)"
          placeholder="Ana Pérez"
          hint="Si una persona tiene varios negocios, con esto se ven juntos."
        />
        <BaseSelect
          v-model="serviceModel"
          :options="SERVICE_OPTIONS"
          label="Servicio"
          placeholder="¿Qué le vendemos?"
          :error="errors.service"
          required
        />
      </div>

      <div class="cadence" role="radiogroup" aria-label="¿Cada cuánto paga?">
        <span class="cadence__label">¿Cada cuánto paga? <span class="req">*</span></span>
        <div class="cadence__options">
          <button
            v-for="option in CADENCE_OPTIONS"
            :key="option.value"
            type="button"
            role="radio"
            class="cadence__option"
            :class="{ 'cadence__option--on': form.billingType === option.value }"
            :aria-checked="form.billingType === option.value"
            @click="pickCadence(option.value)"
          >
            <i :class="option.icon" aria-hidden="true" />
            <span class="cadence__title">{{ option.label }}</span>
            <span class="cadence__desc">{{ option.description }}</span>
          </button>
        </div>
        <p v-if="errors.billingType" class="cadence__error">{{ errors.billingType }}</p>
      </div>

      <div v-if="paysSomething" class="grid grid--3">
        <BaseCurrencyInput
          v-model="form.amount"
          :label="isMonthly ? '¿Cuánto paga al mes?' : '¿Cuánto paga?'"
          :error="errors.amount"
        />
        <BaseDayPicker
          v-if="isMonthly"
          v-model="form.collectionDay"
          label="¿Qué día paga?"
          :error="errors.collectionDay"
        />
        <BaseSelect v-model="form.paymentMethod" :options="PAYMENT_METHOD_OPTIONS" label="¿Con qué paga?" />
      </div>

      <p v-if="form.billingType === 'special'" class="hint">
        <i class="fa-solid fa-lightbulb" aria-hidden="true" />
        Como no es mensual, no se le genera cobro automático: cada cuota o pago con su fecha se crea en
        <strong>Cobros del mes → Nuevo cobro</strong>.
      </p>

      <fieldset v-if="!isEdit" class="pago" :aria-describedby="errors.pago ? 'pago-error' : undefined">
        <legend class="cadence__label">¿Cómo pagó? <span class="req">*</span></legend>
        <div class="pago__options" role="radiogroup" aria-label="¿Cómo pagó?">
          <button
            v-for="option in pagoOptions"
            :key="option.value"
            type="button"
            role="radio"
            class="cadence__option pago__option"
            :class="{ 'cadence__option--on': pago.tipo === option.value }"
            :aria-checked="pago.tipo === option.value"
            @click="pickPago(option.value)"
          >
            <i :class="option.icon" aria-hidden="true" />
            <span class="cadence__title">{{ option.label }}</span>
            <span class="cadence__desc">{{ option.description }}</span>
          </button>
        </div>

        <template v-if="pago.tipo === 'stripe'">
          <p v-if="pago.cargo" class="pago__picked" role="status">
            <i class="fa-solid fa-circle-check" aria-hidden="true" />
            Cargo {{ pago.cargo.id }} · {{ formatMoney(pago.cargo.monto) }} del {{ formatDateShort(pago.cargo.fecha) }}.
            Se llenó el monto, el día de cobro y el método Stripe.
          </p>
          <StripeProfileSearch
            v-if="!fromCharge"
            :initial-query="stripeQuery"
            pickable
            :selected-charge-id="pago.cargo?.id ?? null"
            @pick="onStripePick"
          />
        </template>

        <div v-else-if="pago.tipo === 'manual'" class="grid">
          <BaseCurrencyInput v-model="pago.monto" label="Monto pagado" required />
          <BaseDatePicker v-model="pago.fecha" label="Fecha del pago" :max="today()" :clearable="false" required />
          <BaseSelect v-model="pago.metodo" :options="MANUAL_METHOD_OPTIONS" label="Método" />
          <BaseInput v-model="pago.referencia" label="Referencia" placeholder="N.º de transferencia o cheque" />
        </div>

        <div v-else-if="pago.tipo === 'acuerdo'" class="grid">
          <BaseDatePicker v-model="pago.fecha" label="¿Qué día paga?" :clearable="false" required />
          <BaseCurrencyInput v-model="pago.monto" label="Monto acordado" required />
        </div>

        <BaseTextarea
          v-else-if="pago.tipo === 'cortesia'"
          v-model="pago.motivo"
          label="Motivo de la cortesía"
          :rows="2"
          placeholder="Por qué entra sin pagar"
          required
        />

        <p v-if="errors.pago" id="pago-error" class="cadence__error" role="alert">{{ errors.pago }}</p>
      </fieldset>

      <button
        v-if="!isEdit"
        type="button"
        class="more"
        :aria-expanded="showMore"
        @click="showMore = !showMore"
      >
        <i :class="showMore ? 'fa-solid fa-chevron-up' : 'fa-solid fa-chevron-down'" aria-hidden="true" />
        {{ showMore ? 'Menos opciones' : 'Más opciones (contacto, tipo de cliente, fechas…)' }}
      </button>

      <template v-if="showMore">
        <fieldset class="group">
          <legend><i class="fa-solid fa-address-book" aria-hidden="true" /> Contacto</legend>
          <div class="grid grid--3">
            <BaseInput
              v-model="form.contactEmail"
              label="Email"
              type="email"
              placeholder="ana@empresa.com"
              :error="errors.contactEmail"
            />
            <BaseInput v-model="form.contactPhone" label="Teléfono" placeholder="+593 99 999 9999" />
          </div>
          <div class="grid">
            <BaseInput v-model="form.legalName" label="Razón social" placeholder="Opcional" />
            <ClientCategoryPicker v-model="form.categoryId" />
          </div>
        </fieldset>

        <fieldset v-if="isMonthly" class="group">
          <legend><i class="fa-solid fa-sack-dollar" aria-hidden="true" /> Detalle del cobro</legend>
          <div class="grid">
            <BaseDayPicker v-model="form.issueDay" label="Día de emisión" />
            <BaseInput
              v-model="form.collectionDayLabel"
              label="Etiqueta de cobro"
              placeholder="Ej. Último viernes laborable"
              hint="Texto libre para casos que no encajan en un día fijo."
            />
          </div>
          <ClientSplitsEditor v-model="form.splits" :total="form.amount" />
        </fieldset>

        <fieldset class="group">
          <legend><i class="fa-solid fa-sliders" aria-hidden="true" /> Reglas y fechas</legend>
          <div class="grid grid--3">
            <BaseDatePicker v-model="form.startDate" label="Fecha de inicio" :error="errors.startDate" />
            <BaseMonthPicker v-if="isMonthly" v-model="form.billingStartPeriod" label="Primer mes a facturar" />
            <BaseInput
              v-model="form.graceDays"
              label="Días de gracia propios"
              type="number"
              placeholder="Usa el valor global si lo dejas vacío"
            />
          </div>
          <p v-if="isMonthly" class="hint">
            <i class="fa-solid fa-lightbulb" aria-hidden="true" />
            "Primer mes a facturar" sirve cuando el cliente paga ahora pero el servicio arranca más adelante.
          </p>
          <BaseSwitch
            v-model="form.autoDeactivate"
            label="Auto-desactivación por mora"
            description="Desactiva el espacio del cliente cuando supere los días de gracia."
          />
        </fieldset>

        <ClientBackfillPanel
          v-if="startsInPast && isMonthly"
          :start-date="form.startDate"
          :mark-paid-until="markPaidUntil"
          :generate="generateBackfill"
          @update:mark-paid-until="markPaidUntil = $event"
          @update:generate="generateBackfill = $event"
        />

        <fieldset class="group">
          <legend><i class="fa-solid fa-note-sticky" aria-hidden="true" /> Extras</legend>
          <ClientTagsInput v-model="form.tags" label="Etiquetas" placeholder="Agencia, retainer…" />
          <BaseTextarea v-model="form.notes" label="Notas" :rows="3" placeholder="Acuerdos, condiciones especiales…" />
        </fieldset>
      </template>
    </form>

    <template #footer>
      <BaseButton variant="ghost" icon="fa-solid fa-xmark" @click="close">Cancelar</BaseButton>
      <BaseButton icon="fa-solid fa-floppy-disk" :loading="store.saving" @click="submit">
        {{ isEdit ? 'Guardar cambios' : 'Guardar cliente' }}
      </BaseButton>
    </template>
  </BaseModal>
</template>

<style scoped lang="scss">
.form {
  @include flex-col($sp-5);
}

.cadence {
  @include flex-col($sp-2);
}

.cadence__label {
  @include label-text;
  color: $primary-dark;
}

.req {
  color: $alert-error;
}

.cadence__options {
  display: grid;
  grid-template-columns: 1fr;
  gap: $sp-2;

  @include md {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}

.cadence__option {
  @include flex-col(2px);
  align-items: flex-start;
  text-align: left;
  padding: $sp-3 $sp-4;
  border-radius: $radius-sm;
  border: 1px solid $border-color;
  background: transparent;
  color: $text-secondary;
  cursor: pointer;
  transition: border-color 0.15s ease, background 0.15s ease;

  i {
    color: $primary;
    margin-bottom: 2px;
  }

  &:hover {
    border-color: $primary;
  }

  &--on {
    border-color: $primary;
    background: rgba($primary-light, 0.5);
    color: $primary-dark;
  }
}

.cadence__title {
  font-weight: 700;
  font-size: $fs-sm;
}

.cadence__desc {
  font-size: $fs-xs;
}

.cadence__error {
  font-size: $fs-xs;
  color: $alert-error;
}

.pago {
  @include flex-col($sp-3);
  border: none;
  padding: 0;
  min-width: 0;
}

.pago__options {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: $sp-2;

  @include lg {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }
}

.pago__option {
  min-height: 88px;
}

.pago__picked {
  @include flex(row, flex-start, flex-start, $sp-2);
  padding: $sp-3;
  border-radius: $radius-sm;
  background: $alert-success-bg;
  color: $alert-success;
  font-size: $fs-xs;
  overflow-wrap: anywhere;
}

.more {
  @include flex(row, flex-start, center, $sp-2);
  align-self: flex-start;
  padding: $sp-2 0;
  border: none;
  background: transparent;
  color: $primary;
  font-size: $fs-xs;
  font-weight: 700;
  cursor: pointer;
}

.group {
  @include flex-col($sp-3);
  border: none;

  legend {
    @include label-text;
    color: $primary;
    margin-bottom: $sp-2;

    i {
      margin-right: $sp-2;
    }
  }
}

.hint {
  @include flex(row, flex-start, flex-start, $sp-2);
  font-size: $fs-xs;
  line-height: 1.5;
  color: $text-secondary;

  i {
    color: $alert-warning;
    margin-top: 2px;
  }

  strong {
    color: $primary-dark;
  }
}

.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: $sp-3;

  @include md {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  &--3 {
    @include lg {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }
  }
}
</style>
