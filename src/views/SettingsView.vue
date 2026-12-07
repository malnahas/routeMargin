<script setup>
import { ref, onMounted } from 'vue'

const mpg = ref(10.0)
const fuelPrice = ref(4.25)
const dispatchFee = ref(10)

const errorMessage = ref('')
const savedMessage = ref('')

onMounted(() => {
  const savedSettings = localStorage.getItem('routemargin_settings')
  if (savedSettings) {
    try {
      const parsed = JSON.parse(savedSettings)
      if (parsed.mpg > 0) mpg.value = Number(parsed.mpg)
      if (parsed.fuelPrice >= 0) fuelPrice.value = Number(parsed.fuelPrice)
      if (parsed.dispatchFee >= 0) dispatchFee.value = Number(parsed.dispatchFee)
    } catch {
      // Keep defaults if invalid
    }
  }
})

function saveSettings() {
  savedMessage.value = ''
  if (Number(mpg.value) <= 0) {
    errorMessage.value = 'Default Truck MPG must be greater than 0.'
    return
  }
  if (Number(fuelPrice.value) < 0) {
    errorMessage.value = 'Default Fuel Price cannot be negative.'
    return
  }
  if (Number(dispatchFee.value) < 0 || Number(dispatchFee.value) > 100) {
    errorMessage.value = 'Dispatch Fee must be between 0% and 100%.'
    return
  }

  errorMessage.value = ''
  localStorage.setItem(
    'routemargin_settings',
    JSON.stringify({
      mpg: Number(mpg.value),
      fuelPrice: Number(fuelPrice.value),
      dispatchFee: Number(dispatchFee.value)
    })
  )
  savedMessage.value = '✅ Default settings saved! They will auto-fill the Dashboard calculator.'
}
</script>

<template>
  <div style="max-width: 800px; margin: 1rem auto; padding: 1rem; border: 1px solid #ddd; border-radius: 8px;">
    <h2>⚙️ Preset Default Configuration</h2>

    <div v-if="errorMessage" style="background-color: #fee2e2; color: #991b1b; padding: 0.75rem; border-radius: 6px; margin-top: 1rem;">
      ⚠️ {{ errorMessage }}
    </div>

    <div v-if="savedMessage" style="background-color: #d1fae5; color: #065f46; padding: 0.75rem; border-radius: 6px; margin-top: 1rem;">
      {{ savedMessage }}
    </div>

    <div style="margin-top: 1rem;">
      <label>Default Truck MPG:</label><br>
      <input v-model.number="mpg" type="number" min="0.1" step="0.1" style="padding:4px; margin-bottom:1rem;" /><br>

      <label>Default Regional Fuel Price ($/gal):</label><br>
      <input v-model.number="fuelPrice" type="number" min="0" step="0.01" style="padding:4px; margin-bottom:1rem;" /><br>

      <label>Standard Dispatch Fee (%):</label><br>
      <input v-model.number="dispatchFee" type="number" min="0" max="100" step="0.5" style="padding:4px; margin-bottom:1rem;" /><br>

      <button @click="saveSettings" style="padding: 8px 16px; background-color: #10b981; color: white; border: none; border-radius: 4px; cursor: pointer;">
        Save Settings
      </button>
    </div>
  </div>
</template>