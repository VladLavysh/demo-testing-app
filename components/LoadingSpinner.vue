<template>
  <div class="text-center py-12">
    <div 
      class="inline-block animate-spin rounded-full h-12 w-12 border-b-2"
      :class="colorClass"
    ></div>
    <p class="mt-4 text-slate-600">{{ message }}</p>
  </div>
</template>

<script setup lang="ts">
interface Props {
  message?: string
  color?: 'blue' | 'green' | 'purple' | 'red'
}

const props = withDefaults(defineProps<Props>(), {
  message: 'Loading...',
  color: 'blue'
})

const colorClass = computed(() => {
  const colors = {
    blue: 'border-blue-600',
    green: 'border-green-600',
    purple: 'border-purple-600',
    red: 'border-red-600'
  }
  return colors[props.color]
})
</script>
