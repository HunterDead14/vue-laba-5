<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header class="bg-white shadow">
    <div class="max-w-4xl mx-auto">
      <nav class="flex space-x-4 p-4">
        <RouterLink to="/" class="text-gray-600 hover:text-green-600 font-medium">Home</RouterLink>
        <RouterLink to="/about" class="text-gray-600 hover:text-green-600 font-medium">About</RouterLink>
        <RouterLink to="/contact" class="text-gray-600 hover:text-green-600 font-medium">Contact</RouterLink>
      </nav>
    </div>
  </header>

  <main class="max-w-4xl mx-auto mt-5 px-4">
    <RouterView />
  </main>
</template>