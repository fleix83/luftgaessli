<template>
  <div class="service-selector">
    <h2 class="section-title">Was brauchen Sie?</h2>
    <div class="services-list">
      <AppCheckbox
        v-for="service in services"
        :key="service.id"
        :id="`service-${service.id}`"
        :label="service.name"
        :duration="formatDuration(service.duration_slots)"
        :model-value="isServiceSelected(service.id)"
        @update:model-value="toggleService(service.id)"
      />
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import AppCheckbox from '../common/AppCheckbox.vue'

const props = defineProps({
  services: {
    type: Array,
    required: true
  },
  modelValue: {
    type: Array,
    default: () => []
  }
})

const emit = defineEmits(['update:modelValue'])

const isServiceSelected = (serviceId) => {
  return props.modelValue.includes(serviceId)
}

const toggleService = (serviceId) => {
  const selectedServices = [...props.modelValue]
  const index = selectedServices.indexOf(serviceId)

  if (index > -1) {
    selectedServices.splice(index, 1)
  } else {
    selectedServices.push(serviceId)
  }

  emit('update:modelValue', selectedServices)
}

const formatDuration = (slots) => {
  return `${slots}h`
}
</script>

<style scoped>
.service-selector {
  margin-bottom: var(--spacing-xl);
}

.services-list {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}
</style>
