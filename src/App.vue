<script setup lang="ts">
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-900">
    <header class="bg-white">
      <nav class="flex items-center justify-center gap-6 text-sm">
        <RouterLink class="text-slate-600 hover:text-slate-900" to="/">
          Home
        </RouterLink>
        <RouterLink class="text-slate-600 hover:text-slate-900" to="/about">
          About
        </RouterLink>
      </nav>
    </header>

    <main class="mx-auto w-full max-w-5xl p-4">
      <RouterView />
    </main>
  </div>
</template>
