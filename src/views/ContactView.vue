<script setup lang="ts">
import UserCard from '@/components/UserCard.vue';
</script>

<template>
  <div class="p-5">
    <h1 class="text-2xl font-bold mb-4 text-gray-800">Сторінка контактів</h1>
    <p class="text-gray-600 mb-6">Це наша нова стильна сторінка!</p>

    <div class="max-w-md">
      <UserCard username="Студент Niko" :isActive="true" />
      <UserCard username="Студент Sigma" :isActive="false" />
    </div>
  </div>
</template>