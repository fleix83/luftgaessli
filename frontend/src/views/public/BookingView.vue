<template>
  <div class="screen">
    <h1 class="screen-title">Termin machen</h1>

    <ServiceSelector
      v-model="selectedServices"
      :services="availableServices"
    />

    <ContactForm v-model="customerData" />

    <div class="actions">
      <AppButton @click="handleNext" :disabled="!isFormValid">
        Termin wählen
      </AppButton>
    </div>

    <div class="alternative-contact">
      <p class="section-title" style="margin-top: var(--spacing-xl)">Oder kontaktieren Sie mich direkt:</p>
      <div class="contact-links">
        <a href="https://wa.me/41765756052" class="contact-link" target="_blank">
          <span>📱</span> WhatsApp
        </a>
        <a href="tel:+41765756052" class="contact-link">
          <span>📞</span> 076 575 60 52
        </a>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { useBookingStore } from '../../stores/bookingStore'
import { servicesAPI } from '../../services/api'
import ServiceSelector from '../../components/booking/ServiceSelector.vue'
import ContactForm from '../../components/booking/ContactForm.vue'
import AppButton from '../../components/common/AppButton.vue'

const router = useRouter()
const bookingStore = useBookingStore()

const availableServices = ref([])
const selectedServices = ref(bookingStore.selectedServices || [])
const customerData = ref({ ...bookingStore.customerData })

const isFormValid = computed(() => {
  return (
    selectedServices.value.length > 0 &&
    customerData.value.firstName.trim() !== '' &&
    customerData.value.lastName.trim() !== '' &&
    customerData.value.email.trim() !== '' &&
    validateEmail(customerData.value.email)
  )
})

const validateEmail = (email) => {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return emailRegex.test(email)
}

const handleNext = () => {
  if (!isFormValid.value) {
    return
  }

  bookingStore.setServices(selectedServices.value)
  bookingStore.setCustomerData(customerData.value)

  router.push('/buchen/datum')
}

onMounted(async () => {
  try {
    const response = await servicesAPI.getAll()
    availableServices.value = response.data
  } catch (error) {
    console.error('Failed to load services:', error)
    availableServices.value = [
      { id: 1, name: 'Lebenslauf', duration_slots: 1 },
      { id: 2, name: 'Bewerbungsschreiben', duration_slots: 1 },
      { id: 3, name: 'Etwas anderes', duration_slots: 1 }
    ]
  }
})
</script>

<style scoped>
.actions {
  display: flex;
  justify-content: center;
  margin-top: var(--spacing-xl);
}

.alternative-contact {
  margin-top: var(--spacing-xl);
  padding-top: var(--spacing-xl);
  border-top: 1px solid var(--color-border);
}

.contact-links {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
  margin-top: var(--spacing-md);
}

.contact-link {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--color-text-title);
  font-family: var(--font-primary);
  font-size: 16px;
  text-decoration: none;
  padding: var(--spacing-md);
  background-color: var(--color-bg-white);
  border-radius: 4px;
  transition: background-color 0.2s;
}

.contact-link:hover {
  background-color: var(--color-bg-card);
  text-decoration: none;
}
</style>
