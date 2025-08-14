<template>
  <div class="lg:px-11 py-6 px-7">
    <h1 class="text-2xl font-bold text-gray-800 sm:text-3xl">
      {{ title }}
    </h1>
    <p class="mt-1 text-sm text-gray-500 sm:mt-2 sm:text-base">
      {{ subtitle }}
    </p>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  subtitle: String
})
</script>
h