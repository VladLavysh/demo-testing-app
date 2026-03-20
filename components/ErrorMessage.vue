<template>
  <div class="bg-red-50 border border-red-200 rounded-lg p-6 text-center">
    <p class="text-red-600">{{ message }}</p>
  </div>
</template>

<script setup lang="ts">
interface Props {
  message: string
}

defineProps<Props>()
</script>
