<script setup>
import { ref, onMounted } from 'vue'

const API_URL = 'https://routemargin-api.kemo-expense-splitter-4316.workers.dev'

const savedLoads = ref([])
const isLoading = ref(false)
const statusNotice = ref('')

function normalizeLoad(row) {
  return {
    id: row.id,
    route: row.route ?? '',
    totalMiles: Number(row.total_miles ?? row.totalMiles ?? 0),
    grossPay: Number(row.gross_pay ?? row.grossPay ?? 0),
    fuelCost: Number(row.fuel_cost ?? row.fuelCost ?? 0),
    dispatchFee: Number(row.dispatch_fee ?? row.dispatchFee ?? 0),
    netProfit: Number(row.net_profit ?? row.netProfit ?? 0),
    payPerMile: Number(row.pay_per_mile ?? row.payPerMile ?? 0),
    statusIcon: row.status_icon ?? row.statusIcon ?? '🟡',
    savedAt: row.saved_at ?? row.savedAt ?? ''
  }
}

onMounted(() => {
  loadHistory()
})

async function loadHistory() {
  isLoading.value = true
  statusNotice.value = ''

  try {
    const res = await fetch(`${API_URL}/api/loads`)
    if (!res.ok) {
      throw new Error('Failed to fetch loads from API')
    }
    const rows = await res.json()
    const normalized = Array.isArray(rows) ? rows.map(normalizeLoad) : []
    savedLoads.value = normalized
    localStorage.setItem('routemargin_loads', JSON.stringify(normalized))
  } catch {
    try {
      const localRows = JSON.parse(localStorage.getItem('routemargin_loads') || '[]')
      savedLoads.value = Array.isArray(localRows) ? localRows.map(normalizeLoad) : []
      statusNotice.value = 'Showing cached loads from local storage.'
    } catch {
      savedLoads.value = []
    }
  } finally {
    isLoading.value = false
  }
}

async function deleteLoad(id) {
  statusNotice.value = ''
  const previous = [...savedLoads.value]
  savedLoads.value = savedLoads.value.filter(load => load.id !== id)
  localStorage.setItem('routemargin_loads', JSON.stringify(savedLoads.value))

  try {
    const res = await fetch(`${API_URL}/api/loads/${id}`, { method: 'DELETE' })
    if (!res.ok) {
      throw new Error('Failed to delete load in D1')
    }
  } catch {
    savedLoads.value = previous
    localStorage.setItem('routemargin_loads', JSON.stringify(previous))
    statusNotice.value = 'Could not delete from database. Please try again.'
  }
}

async function clearAllHistory() {
  statusNotice.value = ''
  const previous = [...savedLoads.value]
  savedLoads.value = []
  localStorage.removeItem('routemargin_loads')

  try {
    const res = await fetch(`${API_URL}/api/loads`, { method: 'DELETE' })
    if (!res.ok) {
      throw new Error('Failed to clear loads in D1')
    }
  } catch {
    savedLoads.value = previous
    localStorage.setItem('routemargin_loads', JSON.stringify(previous))
    statusNotice.value = 'Could not clear database loads. Please try again.'
  }
}
</script>

<template>
  <div style="max-width: 800px; margin: 1rem auto; padding: 1rem; border: 1px solid #ddd; border-radius: 8px;">
    <div style="display: flex; justify-content: space-between; align-items: center;">
      <h2>📊 Saved Load Offers Comparison Table</h2>
      <button
        v-if="savedLoads.length > 0"
        @click="clearAllHistory"
        style="padding: 6px 12px; background-color: #ef4444; color: white; border: none; border-radius: 4px; cursor: pointer;"
      >
        Clear All
      </button>
    </div>

    <p v-if="statusNotice" style="color: #92400e; background-color: #fef3c7; padding: 0.5rem 0.75rem; border-radius: 4px; margin-top: 0.75rem;">
      {{ statusNotice }}
    </p>

    <p v-if="isLoading" style="color: #555; margin-top: 1rem;">
      Loading saved loads...
    </p>

    <p v-else-if="savedLoads.length === 0" style="color: #666; margin-top: 1rem;">
      No saved load offers yet. Go to the Dashboard, calculate a route, and click <strong>Save Load Offer</strong>.
    </p>

    <table v-else style="width: 100%; border-collapse: collapse; margin-top: 1rem; text-align: left;">
      <thead>
        <tr style="background-color: #f3f4f6;">
          <th style="padding: 10px; border: 1px solid #ddd;">Route</th>
          <th style="padding: 10px; border: 1px solid #ddd;">Total Mi</th>
          <th style="padding: 10px; border: 1px solid #ddd;">Gross Pay</th>
          <th style="padding: 10px; border: 1px solid #ddd;">Net Profit</th>
          <th style="padding: 10px; border: 1px solid #ddd;">Rate/Mi</th>
          <th style="padding: 10px; border: 1px solid #ddd;">Action</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="load in savedLoads" :key="load.id">
          <td style="padding: 10px; border: 1px solid #ddd;">{{ load.route }}</td>
          <td style="padding: 10px; border: 1px solid #ddd;">{{ Number(load.totalMiles).toLocaleString() }} mi</td>
          <td style="padding: 10px; border: 1px solid #ddd;">${{ Number(load.grossPay).toFixed(2) }}</td>
          <td style="padding: 10px; border: 1px solid #ddd;">${{ Number(load.netProfit).toFixed(2) }}</td>
          <td style="padding: 10px; border: 1px solid #ddd;">${{ Number(load.payPerMile).toFixed(2) }} {{ load.statusIcon }}</td>
          <td style="padding: 10px; border: 1px solid #ddd;">
            <button
              @click="deleteLoad(load.id)"
              style="padding: 4px 8px; background-color: #6b7280; color: white; border: none; border-radius: 4px; cursor: pointer;"
            >
              Delete
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>