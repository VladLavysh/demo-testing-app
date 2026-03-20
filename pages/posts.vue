<script setup lang="ts">
interface Post {
  id: number
  userId: number
  title: string
  body: string
}

const { data: posts, pending, error } = await useFetch<Post[]>(
  'https://jsonplaceholder.typicode.com/posts?_limit=10'
)
</script>

<template>
  <div class="container mx-auto px-4 py-8">
    <div class="mb-8">
      <NuxtLink to="/" class="text-blue-600 hover:text-blue-800 mb-4 inline-block">
        ← Back to Home
      </NuxtLink>
      <h1 class="text-3xl font-bold text-slate-800">Blog Posts</h1>
      <p class="text-slate-600 mt-2">Data fetched from JSONPlaceholder API</p>
    </div>

    <div v-if="pending" class="text-center py-12">
      <div class="inline-block animate-spin rounded-full h-12 w-12 border-b-2 border-green-600"></div>
      <p class="mt-4 text-slate-600">Loading posts...</p>
    </div>

    <div v-else-if="error" class="bg-red-50 border border-red-200 rounded-lg p-6 text-center">
      <p class="text-red-600">Error loading posts: {{ error.message }}</p>
    </div>

    <div v-else-if="posts" class="space-y-6">
      <article
        v-for="post in posts"
        :key="post.id"
        class="bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow"
      >
        <div class="flex items-start justify-between mb-3">
          <h2 class="text-xl font-semibold text-slate-800 capitalize flex-1">
            {{ post.title }}
          </h2>
          <span class="bg-green-100 text-green-800 text-xs font-medium px-2.5 py-0.5 rounded ml-4">
            User {{ post.userId }}
          </span>
        </div>
        <p class="text-slate-600 leading-relaxed">{{ post.body }}</p>
      </article>
    </div>
  </div>
</template>
