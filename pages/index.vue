<template>
  <div class="container mx-auto px-4 py-8">
    <header class="text-center mb-12">
      <img src="/logo.svg" alt="Logo" class="w-24 h-24 mx-auto mb-4" />
      <h1 class="text-4xl font-bold text-slate-800 mb-2">Nuxt 4 Demo App</h1>
      <p class="text-slate-600">Fetching data from open APIs with modern UI</p>
    </header>

    <div class="grid md:grid-cols-3 gap-6 mb-12">
      <NuxtLink to="/users" class="bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow">
        <img src="/icons/users.svg" alt="Users" class="w-12 h-12 text-blue-500 mb-4" />
        <h2 class="text-xl font-semibold text-slate-800 mb-2">Random Users</h2>
        <p class="text-slate-600">Browse random user profiles from RandomUser API</p>
      </NuxtLink>

      <NuxtLink to="/posts" class="bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow">
        <img src="/icons/activity.svg" alt="Posts" class="w-12 h-12 text-green-500 mb-4" />
        <h2 class="text-xl font-semibold text-slate-800 mb-2">Blog Posts</h2>
        <p class="text-slate-600">Read posts from JSONPlaceholder API</p>
      </NuxtLink>

      <NuxtLink to="/photos" class="bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow">
        <img src="/icons/star.svg" alt="Photos" class="w-12 h-12 text-purple-500 mb-4" />
        <h2 class="text-xl font-semibold text-slate-800 mb-2">Photo Gallery</h2>
        <p class="text-slate-600">Explore photos from Picsum API</p>
      </NuxtLink>
    </div>

    <footer class="text-center text-slate-500 text-sm">
      <p>Built with Nuxt 4 + TailwindCSS</p>
    </footer>
  </div>
</template>
