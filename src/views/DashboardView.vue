<script setup>
import { ref, computed, onMounted } from 'vue'

const API_URL = 'https://routemargin-api.kemo-expense-splitter-4316.workers.dev'

const origin = ref('Rio Rico, AZ')
const destination = ref('Lavonia, GA')
const loadedMiles = ref(1800)
const deadheadMiles = ref(150)
const offeredPay = ref(2400)
const mpg = ref(10)
const fuelPrice = ref(4.25)
const dispatchRate = ref(10)

const errorMessage = ref('')
const saveMessage = ref('')
const isSaving = ref(false)

onMounted(async () => {
  try {
    const res = await fetch(`${API_URL}/api/settings`)
    if (res.ok) {
      const data = await res.json()
      if (Number(data.mpg) > 0) mpg.value = Number(data.mpg)
      if (Number(data.fuel_price) >= 0) fuelPrice.value = Number(data.fuel_price)
      if (Number(data.dispatch_fee) >= 0) dispatchRate.value = Number(data.dispatch_fee)
      return
    }
  } catch {
    // Fall back to localStorage if API request fails
  }

  const savedSettings = localStorage.getItem('routemargin_settings')
  if (savedSettings) {
    try {
      const parsed = JSON.parse(savedSettings)
      if (parsed.mpg > 0) mpg.value = Number(parsed.mpg)
      if (parsed.fuelPrice >= 0) fuelPrice.value = Number(parsed.fuelPrice)
      if (parsed.dispatchFee >= 0) dispatchRate.value = Number(parsed.dispatchFee)
    } catch {
      // Ignore malformed settings
    }
  }
})

const validationError = computed(() => {
  if (!origin.value.trim() || !destination.value.trim()) {
    return 'Origin and Destination cannot be empty.'
  }
  if (Number(loadedMiles.value) < 0 || Number(deadheadMiles.value) < 0) {
    return 'Loaded Miles and Deadhead Miles cannot be negative.'
  }
  if (Number(loadedMiles.value) + Number(deadheadMiles.value) <= 0) {
    return 'Total Mileage must be greater than 0.'
  }
  if (Number(offeredPay.value) < 0) {
    return 'Offered Pay cannot be negative.'
  }
  if (Number(mpg.value) <= 0) {
    return 'Truck MPG must be greater than 0 to avoid division by zero.'
  }
  if (Number(fuelPrice.value) < 0) {
    return 'Fuel Price cannot be negative.'
  }
  return ''
})

const totalMiles = computed(() => Math.max(0, Number(loadedMiles.value) + Number(deadheadMiles.value)))
const fuelCost = computed(() => (Number(mpg.value) > 0 && Number(fuelPrice.value) >= 0) ? (totalMiles.value / Number(mpg.value)) * Number(fuelPrice.value) : 0)
const dispatchFee = computed(() => Math.max(0, Number(offeredPay.value)) * (Number(dispatchRate.value) / 100))
const netProfit = computed(() => Number(offeredPay.value) - fuelCost.value - dispatchFee.value)
const payPerMile = computed(() => totalMiles.value > 0 ? netProfit.value / totalMiles.value : 0)

const bannerStatus = computed(() => {
  if (payPerMile.value >= 1.50) return { text: '🟢 Profitable Route', color: '#d1fae5', textColor: '#065f46', icon: '🟢' }
  if (payPerMile.value >= 1.00) return { text: '🟡 Caution / Fair Margin', color: '#fef3c7', textColor: '#92400e', icon: '🟡' }
  return { text: '🔴 Unfavorable / Financial Loss', color: '#fee2e2', textColor: '#991b1b', icon: '🔴' }
})

async function saveLoadOffer() {
  saveMessage.value = ''
  if (validationError.value) {
    errorMessage.value = validationError.value
    return
  }
  errorMessage.value = ''
  isSaving.value = true

  const newLoad = {
    route: `${origin.value.trim()} ➔ ${destination.value.trim()}`,
    totalMiles: totalMiles.value,
    grossPay: Number(offeredPay.value),
    fuelCost: fuelCost.value,
    dispatchFee: dispatchFee.value,
    netProfit: netProfit.value,
    payPerMile: payPerMile.value,
    statusIcon: bannerStatus.value.icon,
    savedAt: new Date().toLocaleDateString()
  }

  try {
    const res = await fetch(`${API_URL}/api/loads`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(newLoad)
    })

    if (!res.ok) {
      throw new Error('Failed to save load to database')
    }

    const savedRecord = await res.json()
    const existing = JSON.parse(localStorage.getItem('routemargin_loads') || '[]')
    existing.unshift({ ...newLoad, id: savedRecord.id ?? Date.now() })
    localStorage.setItem('routemargin_loads', JSON.stringify(existing))

    saveMessage.value = '✅ Load offer saved to database! View it in the History tab.'
  } catch {
    const existing = JSON.parse(localStorage.getItem('routemargin_loads') || '[]')
    existing.unshift({ ...newLoad, id: Date.now() })
    localStorage.setItem('routemargin_loads', JSON.stringify(existing))
    saveMessage.value = '⚠️ Saved locally (offline fallback). Check API connection for D1 sync.'
  } finally {
    isSaving.value = false
  }
}
</script>

<template>
  <div style="max-width: 800px; margin: 1rem auto; padding: 1rem; border: 1px solid #ddd; border-radius: 8px;">
    <h2>🚛 Dashboard Load Calculator</h2>

    <div :style="{ backgroundColor: bannerStatus.color, color: bannerStatus.textColor, padding: '1rem', borderRadius: '6px', fontWeight: 'bold', marginBottom: '1.5rem', textAlign: 'center' }">
      {{ bannerStatus.text }} (True Rate: ${{ payPerMile.toFixed(2) }}/mi)
    </div>

    <div v-if="errorMessage || validationError" style="background-color: #fee2e2; color: #991b1b; padding: 0.75rem; border-radius: 6px; margin-bottom: 1rem;">
      ⚠️ {{ errorMessage || validationError }}
    </div>

    <div v-if="saveMessage" style="background-color: #d1fae5; color: #065f46; padding: 0.75rem; border-radius: 6px; margin-bottom: 1rem;">
      {{ saveMessage }}
    </div>

    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem;">
      <div>
        <h3>Route Inputs</h3>
        <label>Origin:</label><br><input v-model="origin" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Destination:</label><br><input v-model="destination" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Loaded Miles:</label><br><input v-model.number="loadedMiles" type="number" min="0" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Deadhead Miles:</label><br><input v-model.number="deadheadMiles" type="number" min="0" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Offered Pay ($):</label><br><input v-model.number="offeredPay" type="number" min="0" step="0.01" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Truck MPG:</label><br><input v-model.number="mpg" type="number" min="0.1" step="0.1" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Fuel Price ($/gal):</label><br><input v-model.number="fuelPrice" type="number" min="0" step="0.01" style="width:100%; margin-bottom:1rem; padding:4px;" />
      </div>

      <div style="background-color: #f9f9f9; padding: 1rem; border-radius: 6px;">
        <h3>Financial Profit Breakdown</h3>
        <p><strong>Gross Offered Pay:</strong> ${{ Number(offeredPay || 0).toFixed(2) }}</p>
        <p><strong>Total Mileage:</strong> {{ totalMiles.toLocaleString() }} mi</p>
        <p><strong>Estimated Fuel Cost:</strong> ${{ fuelCost.toFixed(2) }}</p>
        <p><strong>Dispatch Fee ({{ dispatchRate }}%):</strong> ${{ dispatchFee.toFixed(2) }}</p>
        <hr>
        <p style="font-size: 1.2rem;"><strong>Net Profit:</strong> ${{ netProfit.toFixed(2) }}</p>
        <p><strong>True Pay Per Mile:</strong> ${{ payPerMile.toFixed(2) }}/mi</p>
        <button @click="saveLoadOffer" :disabled="isSaving" style="width: 100%; padding: 10px; margin-top: 1rem; background-color: #2563eb; color: white; border: none; border-radius: 4px; cursor: pointer;">
          {{ isSaving ? 'Saving...' : 'Save Load Offer' }}
        </button>
      </div>
    </div>
  </div>
</template>