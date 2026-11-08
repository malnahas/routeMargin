<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header style="background-color: #1e293b; color: white; padding: 1rem; font-family: sans-serif;">
    <div style="max-width: 800px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center;">
      <h1 style="margin: 0; font-size: 1.5rem;">RouteMargin</h1>
      <nav style="display: flex; gap: 1.5rem;">
        <RouterLink to="/" style="color: white; text-decoration: none; font-weight: bold;">Calculator</RouterLink>
        <RouterLink to="/history" style="color: white; text-decoration: none; font-weight: bold;">History</RouterLink>
        <RouterLink to="/settings" style="color: white; text-decoration: none; font-weight: bold;">Settings</RouterLink>
      </nav>
    </div>
  </header>

  <main style="font-family: sans-serif;">
    <RouterView />
  </main>
</template>