<script setup lang="ts">
defineProps<{
  error: {
    statusCode?: number
  }
}>()
</script>

<template>
  <main class="error-page">
    <section class="error-content">
      <template v-if="error.statusCode === 404">
        <p class="error-code">404</p>
        <h1>Page not found</h1>
        <p>Sorry, we couldn't find the page you're looking for.</p>
      </template>
      <template v-else>
        <p class="error-code">{{ error.statusCode || 'Error' }}</p>
        <h1>Something went wrong</h1>
        <p>An unexpected error occurred while loading this page. Please try again or return home.</p>
      </template>

      <NuxtLink class="home-link" to="/">Return home</NuxtLink>
    </section>
  </main>
</template>

<style scoped>
.error-page {
  display: grid;
  min-height: 100vh;
  place-items: center;
  padding: 24px;
  text-align: center;
}

.error-content {
  width: min(100%, 560px);
}

.error-code {
  margin: 0 0 12px;
  color: #fff;
  font-size: clamp(56px, 12vw, 96px);
  font-weight: 700;
  line-height: 1;
}

h1 {
  margin: 0;
  color: #fff;
  font-size: clamp(28px, 6vw, 40px);
}

.error-content > p:not(.error-code) {
  margin: 16px 0 24px;
  line-height: 1.6;
}

.home-link {
  display: inline-flex;
  padding: 12px 18px;
  border-radius: 6px;
  background: #2c65b4;
  color: #fff;
  font-weight: 700;
  text-decoration: none;
}

.home-link:hover {
  background: #24589f;
}

.home-link:focus-visible {
  outline: 3px solid #fff;
  outline-offset: 3px;
}
</style>
