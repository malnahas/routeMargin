<script setup>
import { ref, computed } from 'vue'

const origin = ref('Rio Rico, AZ')
const destination = ref('Lavonia, GA')
const loadedMiles = ref(1800)
const deadheadMiles = ref(150)
const offeredPay = ref(2400)
const mpg = ref(10)
const fuelPrice = ref(4.25)

const totalMiles = computed(() => Number(loadedMiles.value) + Number(deadheadMiles.value))
const fuelCost = computed(() => mpg.value > 0 ? (totalMiles.value / mpg.value) * fuelPrice.value : 0)
const dispatchFee = computed(() => Number(offeredPay.value) * 0.10)
const netProfit = computed(() => offeredPay.value - fuelCost.value - dispatchFee.value)
const payPerMile = computed(() => totalMiles.value > 0 ? netProfit.value / totalMiles.value : 0)

const bannerStatus = computed(() => {
  if (payPerMile.value >= 1.50) return { text: '🟢 Profitable Route', color: '#d1fae5', textColor: '#065f46' }
  if (payPerMile.value >= 1.00) return { text: '🟡 Caution / Fair Margin', color: '#fef3c7', textColor: '#92400e' }
  return { text: '🔴 Unfavorable / Financial Loss', color: '#fee2e2', textColor: '#991b1b' }
})
</script>

<template>
  <div style="max-width: 800px; margin: 1rem auto; padding: 1rem; border: 1px solid #ddd; border-radius: 8px;">
    <h2>🚛 Dashboard Load Calculator</h2>
    
    <div :style="{ backgroundColor: bannerStatus.color, color: bannerStatus.textColor, padding: '1rem', borderRadius: '6px', fontWeight: 'bold', marginBottom: '1.5rem', textAlign: 'center' }">
      {{ bannerStatus.text }} (True Rate: ${{ payPerMile.toFixed(2) }}/mi)
    </div>

    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem;">
      <div>
        <h3>Route Inputs</h3>
        <label>Origin:</label><br><input v-model="origin" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Destination:</label><br><input v-model="destination" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Loaded Miles:</label><br><input v-model="loadedMiles" type="number" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Deadhead Miles:</label><br><input v-model="deadheadMiles" type="number" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Offered Pay ($):</label><br><input v-model="offeredPay" type="number" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Truck MPG:</label><br><input v-model="mpg" type="number" style="width:100%; margin-bottom:1rem; padding:4px;" /><br>
        <label>Fuel Price ($/gal):</label><br><input v-model="fuelPrice" type="number" style="width:100%; margin-bottom:1rem; padding:4px;" />
      </div>

      <div style="background-color: #f9f9f9; padding: 1rem; border-radius: 6px;">
        <h3>Financial Profit Breakdown</h3>
        <p><strong>Gross Offered Pay:</strong> ${{ offeredPay }}</p>
        <p><strong>Total Mileage:</strong> {{ totalMiles }} mi</p>
        <p><strong>Estimated Fuel Cost:</strong> ${{ fuelCost.toFixed(2) }}</p>
        <p><strong>Dispatch Fee (10%):</strong> ${{ dispatchFee.toFixed(2) }}</p>
        <hr>
        <p style="font-size: 1.2rem;"><strong>Net Profit:</strong> ${{ netProfit.toFixed(2) }}</p>
        <p><strong>True Pay Per Mile:</strong> ${{ payPerMile.toFixed(2) }}/mi</p>
        <button style="width: 100%; padding: 10px; margin-top: 1rem; background-color: #2563eb; color: white; border: none; border-radius: 4px; cursor: pointer;">Save Load Offer</button>
      </div>
    </div>
  </div>
</template>