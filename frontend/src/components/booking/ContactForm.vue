<template>
  <div class="contact-form">
    <h2 class="section-title">Kontakt</h2>

    <AppInput
      id="firstName"
      label="Vorname"
      v-model="formData.firstName"
      required
      placeholder="Ihr Vorname"
    />

    <AppInput
      id="lastName"
      label="Nachname"
      v-model="formData.lastName"
      required
      placeholder="Ihr Nachname"
    />

    <AppInput
      id="email"
      type="email"
      label="Email"
      v-model="formData.email"
      required
      placeholder="ihre.email@beispiel.com"
    />

    <AppInput
      id="phone"
      type="tel"
      label="Telefon"
      v-model="formData.phone"
      placeholder="+41 76 123 45 67"
    />

    <h2 class="section-title" style="margin-top: var(--spacing-xl)">Ich brauche...</h2>
    <AppInput
      id="notes"
      type="textarea"
      v-model="formData.notes"
      placeholder="Optional: Beschreiben Sie kurz, was Sie benötigen"
      :rows="4"
    />
  </div>
</template>

<script setup>
import { reactive, watch } from 'vue'
import AppInput from '../common/AppInput.vue'

const props = defineProps({
  modelValue: {
    type: Object,
    default: () => ({
      firstName: '',
      lastName: '',
      email: '',
      phone: '',
      notes: ''
    })
  }
})

const emit = defineEmits(['update:modelValue'])

const formData = reactive({ ...props.modelValue })

watch(formData, (newValue) => {
  emit('update:modelValue', { ...newValue })
})
</script>

<style scoped>
.contact-form {
  margin-bottom: var(--spacing-xl);
}
</style>
