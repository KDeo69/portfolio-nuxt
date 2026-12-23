<script setup lang="ts">
useHead({
  title: 'About Kristoffer Deocareza',
})

useSeoMeta({
  description: 'Learn about Kristoffer Deocareza\'s interests, goals, and aspirations in development.',
  ogTitle: 'About Kristoffer Deocareza',
  ogDescription: 'Get to know Kristoffer Deocareza and his journey toward becoming a developer.',
})
</script>

<template>
  <main>
    <SiteNavigation page-title="ABOUT" />

    <section class="about-panel card bg-secondary text-secondary-content shadow-xl">
      <div class="card-body px-6 py-6 md:px-14 md:py-12">
        <h1>About</h1>
        <p class="text-pretty">
          I am a curious and eager learner. I am willing to explore new knowledge and improve my
          skills about things that can help me grow and achieve my dreams. I also like to cook,
          play video games, and watch romcom animes.
        </p>
        <p class="text-pretty">
          One of my biggest aspirations is to become a successful full-stack developer. I want to
          master both front-end and back-end development so I can create complete and meaningful
          projects that people can use and appreciate as a developer, but so far I can only handle
          backend since I'm not that great with UI design. Every project I finish is not only a
          learning experience for me but also a step closer to my future goals. I aim to build a
          strong portfolio by completing my project checklist and eventually selling some of my
          projects to profit and keep some to expand.
        </p>
      </div>
    </section>
  </main>
</template>
