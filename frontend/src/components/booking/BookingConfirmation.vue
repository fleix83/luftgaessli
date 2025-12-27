<template>
  <div class="booking-confirmation">
    <div class="confirmation-section">
      <h2 class="section-title">Ihr Termin</h2>
      <div class="termin-box">
        <p><strong>{{ formattedDate }}</strong></p>
        <p>{{ timeDisplay }}</p>
      </div>
    </div>

    <div class="confirmation-section">
      <h2 class="section-title">Adresse</h2>
      <div class="termin-box">
        <p>Luftgässlein 3</p>
        <p>Basel</p>
        <p>1. Stock</p>
      </div>
    </div>

    <div class="confirmation-section">
      <h2 class="section-title">Ihre Buchung</h2>
      <div class="termin-box">
        <div v-for="service in services" :key="service.id" class="service-item">
          <span>{{ service.name }}</span>
          <span>CHF {{ service.price }}</span>
        </div>
        <div class="total">
          <strong>Total</strong>
          <strong>CHF {{ totalPrice }}</strong>
        </div>
      </div>
    </div>

    <div class="confirmation-section">
      <h2 class="section-title">Hinweise</h2>
      <div class="termin-box hints">
        <p>Bitte bringen Sie alle vorhandenen Unterlagen mit: Zeugnisse, Lebenslauf (falls vorhanden), bereits vorhandene Dokumente...</p>
        <p>Bei Fragen, kontaktieren Sie mich. Ich freue mich auf Sie.</p>
      </div>
    </div>

    <div class="confirmation-section">
      <h2 class="section-title">Kontakt</h2>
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
import { computed } from 'vue'

const props = defineProps({
  confirmation: {
    type: Object,
    required: true
  },
  services: {
    type: Array,
    required: true
  }
})

const formattedDate = computed(() => {
  const date = new Date(props.confirmation.date)
  return date.toLocaleDateString('de-DE', {
    weekday: 'long',
    day: '2-digit',
    month: 'long',
    year: 'numeric'
  })
})

const timeDisplay = computed(() => {
  const slot = props.confirmation.slot
  return `${slot.start_slot.toString().padStart(2, '0')}:00 - ${slot.end_slot.toString().padStart(2, '0')}:00 Uhr`
})

const totalPrice = computed(() => {
  return props.services.reduce((sum, service) => sum + parseFloat(service.price || 0), 0)
})
</script>

<style scoped>
.booking-confirmation {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xl);
}

.confirmation-section {
  margin-bottom: var(--spacing-md);
}

.termin-box {
  background-color: var(--color-bg-white);
  border-radius: 8px;
  padding: 16px 20px;
  font-family: var(--font-primary);
  font-size: 16px;
  color: #000;
}

.termin-box p {
  margin: 8px 0;
}

.hints p {
  margin: 12px 0;
  line-height: 1.6;
}

.service-item {
  display: flex;
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px solid var(--color-border);
}

.total {
  display: flex;
  justify-content: space-between;
  padding-top: 12px;
  margin-top: 8px;
  font-size: 18px;
}

.contact-links {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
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
