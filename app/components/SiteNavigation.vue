<script setup lang="ts">
defineProps<{
  pageTitle: string
}>()
</script>

<template>
  <header class="site-navbar">
    <nav class="site-nav-inner" aria-label="Main navigation">
      <NuxtLink class="home-link" to="/">
        <strong>{{ pageTitle }} | Kristoffer Deocareza</strong>
      </NuxtLink>

      <div class="desktop-links">
        <NuxtLink to="/">Home</NuxtLink>
        <NuxtLink to="/about">About</NuxtLink>
        <NuxtLink to="/certifications">Certifications</NuxtLink>
        <NuxtLink to="/techstack">Techstack</NuxtLink>
      </div>

      <details class="mobile-menu">
        <summary aria-label="Open navigation menu">
          <span />
          <span />
          <span />
        </summary>
        <div class="mobile-links">
          <NuxtLink to="/">Home</NuxtLink>
          <NuxtLink to="/about">About</NuxtLink>
          <NuxtLink to="/certifications">Certifications</NuxtLink>
          <NuxtLink to="/techstack">Techstack</NuxtLink>
        </div>
      </details>
    </nav>
  </header>
</template>
