<script setup lang="ts">
interface Photo {
  id: string
  author: string
  width: number
  height: number
  url: string
  download_url: string
}

const { data: photos, pending, error } = await useFetch<Photo[]>(
  'https://picsum.photos/v2/list?page=1&limit=12'
)
</script>

<template>
  <div class="container mx-auto px-4 py-8">
    <div class="mb-8">
      <NuxtLink to="/" class="text-blue-600 hover:text-blue-800 mb-4 inline-block">
        ← Back to Home
      </NuxtLink>
      <h1 class="text-3xl font-bold text-slate-800">Photo Gallery</h1>
      <p class="text-slate-600 mt-2">Beautiful photos from Picsum Photos API</p>
    </div>

    <div v-if="pending" class="text-center py-12">
      <div class="inline-block animate-spin rounded-full h-12 w-12 border-b-2 border-purple-600"></div>
      <p class="mt-4 text-slate-600">Loading photos...</p>
    </div>

    <div v-else-if="error" class="bg-red-50 border border-red-200 rounded-lg p-6 text-center">
      <p class="text-red-600">Error loading photos: {{ error.message }}</p>
    </div>

    <div v-else-if="photos" class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
      <div
        v-for="photo in photos"
        :key="photo.id"
        class="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-lg transition-shadow"
      >
        <img
          :src="`${photo.download_url}?w=400&h=300`"
          :alt="`Photo by ${photo.author}`"
          class="w-full h-64 object-cover"
        />
        <div class="p-4">
          <p class="text-slate-800 font-semibold">{{ photo.author }}</p>
          <p class="text-slate-500 text-sm">{{ photo.width }} × {{ photo.height }}</p>
          <a
            :href="photo.url"
            target="_blank"
            rel="noopener noreferrer"
            class="text-purple-600 hover:text-purple-800 text-sm mt-2 inline-block"
          >
            View Original →
          </a>
        </div>
      </div>
    </div>
  </div>
</template>
