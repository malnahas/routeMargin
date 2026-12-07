<script setup>
import { ref, onMounted } from 'vue'

const API_URL =
  import.meta.env.VITE_API_URL ||
  'https://routemargin-api.kemo-expense-splitter-4316.workers.dev'

const mpg = ref(10.0)
const fuelPrice = ref(4.25)
const dispatchFee = ref(10)

const errorMessage = ref('')
const savedMessage = ref('')
const isSaving = ref(false)

onMounted(async () => {
  try {
    const res = await fetch(`${API_URL}/api/settings`)
    if (res.ok) {
      const data = await res.json()
      const apiMpg = Number(data.mpg)
      const apiFuelPrice = Number(data.fuel_price ?? data.fuelPrice)
      const apiDispatchFee = Number(data.dispatch_fee ?? data.dispatchFee)

      if (apiMpg > 0) mpg.value = apiMpg
      if (apiFuelPrice >= 0) fuelPrice.value = apiFuelPrice
      if (apiDispatchFee >= 0) dispatchFee.value = apiDispatchFee

      localStorage.setItem(
        'routemargin_settings',
        JSON.stringify({
          mpg: mpg.value,
          fuelPrice: fuelPrice.value,
          dispatchFee: dispatchFee.value
        })
      )
      return
    }
  } catch {
    // Fall back to localStorage if the API is unreachable
  }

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

async function saveSettings() {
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
  isSaving.value = true

  const payload = {
    mpg: Number(mpg.value),
    fuelPrice: Number(fuelPrice.value),
    dispatchFee: Number(dispatchFee.value)
  }

  try {
    const res = await fetch(`${API_URL}/api/settings`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    })

    if (!res.ok) {
      throw new Error(`HTTP ${res.status}`)
    }

    localStorage.setItem('routemargin_settings', JSON.stringify(payload))
    savedMessage.value =
      '✅ Default settings saved to database! They will auto-fill the Dashboard calculator.'
  } catch (err) {
    errorMessage.value = `Failed to save to API (${err.message}). Saved locally as backup.`
    localStorage.setItem('routemargin_settings', JSON.stringify(payload))
  } finally {
    isSaving.value = false
  }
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

      <button
        @click="saveSettings"
        :disabled="isSaving"
        style="padding: 8px 16px; background-color: #10b981; color: white; border: none; border-radius: 4px; cursor: pointer;"
      >
        {{ isSaving ? 'Saving...' : 'Save Settings' }}
      </button>
    </div>
  </div>
</template>