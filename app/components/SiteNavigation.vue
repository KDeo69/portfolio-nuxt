<script setup lang="ts">
import {
  BadgeCheck,
  CircleUserRound,
  House,
  Layers,
  Menu,
} from '@lucide/vue'

defineProps<{
  pageTitle: string
}>()
</script>

<template>
  <header class="site-navbar navbar bg-secondary text-secondary-content shadow-md">
    <nav class="site-nav-inner" aria-label="Main navigation">
      <span class="home-link">
        <strong>Kristoffer Deocareza | {{ pageTitle }}</strong>
      </span>

      <ul class="desktop-links menu menu-horizontal">
        <li><NuxtLink to="/"><House :size="17" aria-hidden="true" /> Home</NuxtLink></li>
        <li><NuxtLink to="/about"><CircleUserRound :size="17" aria-hidden="true" /> About</NuxtLink></li>
        <li><NuxtLink to="/certifications"><BadgeCheck :size="17" aria-hidden="true" /> Certifications</NuxtLink></li>
        <li><NuxtLink to="/techstack"><Layers :size="17" aria-hidden="true" /> Techstack</NuxtLink></li>
      </ul>

      <details class="mobile-menu dropdown dropdown-end">
        <summary class="btn btn-square btn-ghost" aria-label="Open navigation menu">
          <Menu :size="22" aria-hidden="true" />
        </summary>
        <ul class="mobile-links menu dropdown-content z-10 mt-2 w-52 rounded-box bg-secondary p-2 shadow-lg">
          <li><NuxtLink to="/"><House :size="17" aria-hidden="true" /> Home</NuxtLink></li>
          <li><NuxtLink to="/about"><CircleUserRound :size="17" aria-hidden="true" /> About</NuxtLink></li>
          <li><NuxtLink to="/certifications"><BadgeCheck :size="17" aria-hidden="true" /> Certifications</NuxtLink></li>
          <li><NuxtLink to="/techstack"><Layers :size="17" aria-hidden="true" /> Techstack</NuxtLink></li>
        </ul>
      </details>
    </nav>
  </header>
</template>
