<script setup lang="ts">
useHead({
  title: 'Kristoffer Deocareza | Aspiring Backend Developer',
})

useSeoMeta({
  description: 'Explore Kristoffer Deocareza\'s portfolio.',
  ogTitle: 'Kristoffer Deocareza | Portfolio',
  ogDescription: 'Discover the portfolio of Kristoffer Deocareza, an aspiring backend developer.',
})
</script>

<template>
  <main>
    <SiteNavigation page-title="HOME" />

    <section class="home-hero">
      <div class="home-portrait-wrap">
        <div class="avatar">
          <div class="w-60 rounded-full">
            <img src="/images/deocarezaportfoliopic.png" alt="Kristoffer Deocareza">
          </div>
        </div>
      </div>

      <div class="home-copy">
        <h1>Hi, I'm Kristoffer Deocareza.</h1>
        <p class="home-description">
            An aspiring backend developer
        </p>
        <div class="home-social-links">
          <a
            class="btn btn-square"
            href="https://ph.jobstreet.com/profiles/ktp0l94dl5"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="JobStreet profile"
            title="JobStreet"
          >
            <img src="/images/smalljobstreetbuttonpic.png" alt="">
          </a>
          <a
            class="btn btn-square"
            href="https://github.com/KDeo69"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="GitHub profile"
            title="GitHub"
          >
            <img src="/images/smallgithubbuttonpic.png" alt="">
          </a>
        </div>
      </div>
    </section>
  </main>
</template>
