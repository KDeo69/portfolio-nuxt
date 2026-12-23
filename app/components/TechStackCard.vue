<script setup lang="ts">
defineProps<{
  name: string
  image: string
}>()
</script>

<template>
  <article class="techstack-card card bg-secondary text-secondary-content shadow-sm">
    <img
      class="techstack-logo"
      :class="{
        'techstack-logo-css': name === 'CSS',
        'techstack-logo-small': ['C', 'Git', 'GitHub', 'PostgreSQL'].includes(name),
        'techstack-logo-android-studio': name === 'Android Studio',
      }"
      :src="image"
      :alt="`${name} logo`"
    >
    <h2>{{ name }}</h2>
  </article>
</template>
