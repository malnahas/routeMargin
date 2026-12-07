<script setup>
import { ref, onMounted } from 'vue'

const savedLoads = ref([])

onMounted(() => {
  loadHistory()
})

function loadHistory() {
  try {
    savedLoads.value = JSON.parse(localStorage.getItem('routemargin_loads') || '[]')
  } catch {
    savedLoads.value = []
  }
}

function deleteLoad(id) {
  savedLoads.value = savedLoads.value.filter(load => load.id !== id)
  localStorage.setItem('routemargin_loads', JSON.stringify(savedLoads.value))
}

function clearAllHistory() {
  savedLoads.value = []
  localStorage.removeItem('routemargin_loads')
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

    <p v-if="savedLoads.length === 0" style="color: #666; margin-top: 1rem;">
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