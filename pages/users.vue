<script setup lang="ts">
interface User {
  login: { uuid: string }
  name: { first: string; last: string; title: string }
  email: string
  location: { city: string; country: string }
  picture: { large: string }
}

const { data: users, pending, error } = await useFetch<{ results: User[] }>(
  'https://randomuser.me/api/?results=12'
)
</script>

<template>
  <div class="container mx-auto px-4 py-8">
    <div class="mb-8">
      <NuxtLink to="/" class="text-blue-600 hover:text-blue-800 mb-4 inline-block">
        ← Back to Home
      </NuxtLink>
      <h1 class="text-3xl font-bold text-slate-800">Random Users</h1>
      <p class="text-slate-600 mt-2">Data fetched from RandomUser.me API</p>
    </div>

    <div v-if="pending" class="text-center py-12">
      <div class="inline-block animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
      <p class="mt-4 text-slate-600">Loading users...</p>
    </div>

    <div v-else-if="error" class="bg-red-50 border border-red-200 rounded-lg p-6 text-center">
      <p class="text-red-600">Error loading users: {{ error.message }}</p>
    </div>

    <div v-else-if="users" class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
      <div
        v-for="user in users.results"
        :key="user.login.uuid"
        class="bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow"
      >
        <img
          :src="user.picture.large"
          :alt="`${user.name.first} ${user.name.last}`"
          class="w-24 h-24 rounded-full mx-auto mb-4"
        />
        <h3 class="text-xl font-semibold text-slate-800 text-center">
          {{ user.name.title }} {{ user.name.first }} {{ user.name.last }}
        </h3>
        <p class="text-slate-600 text-center mt-2">{{ user.email }}</p>
        <p class="text-slate-500 text-center text-sm mt-1">
          {{ user.location.city }}, {{ user.location.country }}
        </p>
      </div>
    </div>
  </div>
</template>
