<script setup lang="ts">
defineProps<{
  pageTitle: string
}>()
</script>

<template>
  <header class="site-navbar navbar bg-secondary text-secondary-content shadow-md">
    <nav class="site-nav-inner" aria-label="Main navigation">
      <NuxtLink class="home-link btn btn-ghost" to="/">
        <strong>{{ pageTitle }} | Kristoffer Deocareza</strong>
      </NuxtLink>

      <ul class="desktop-links menu menu-horizontal">
        <li><NuxtLink to="/">Home</NuxtLink></li>
        <li><NuxtLink to="/about">About</NuxtLink></li>
        <li><NuxtLink to="/certifications">Certifications</NuxtLink></li>
        <li><NuxtLink to="/techstack">Techstack</NuxtLink></li>
      </ul>

      <details class="mobile-menu dropdown dropdown-end">
        <summary class="btn btn-square btn-ghost" aria-label="Open navigation menu">
          <span />
          <span />
          <span />
        </summary>
        <ul class="mobile-links menu dropdown-content z-10 mt-2 w-52 rounded-box bg-secondary p-2 shadow-lg">
          <li><NuxtLink to="/">Home</NuxtLink></li>
          <li><NuxtLink to="/about">About</NuxtLink></li>
          <li><NuxtLink to="/certifications">Certifications</NuxtLink></li>
          <li><NuxtLink to="/techstack">Techstack</NuxtLink></li>
        </ul>
      </details>
    </nav>
  </header>
</template>
