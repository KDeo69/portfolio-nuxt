<script setup lang="ts">
import androidStudioLogo from '../images/androidstudio.png'
import cLogo from '../images/c.png'
import cssLogo from '../images/css.png'
import gitLogo from '../images/git.png'
import githubLogo from '../images/github.png'
import htmlLogo from '../images/html.png'
import javaLogo from '../images/java.png'
import javascriptLogo from '../images/javascript.png'
import postgresqlLogo from '../images/postgresql.png'

const technologies = [
  { name: 'HTML', image: htmlLogo },
  { name: 'CSS', image: cssLogo },
  { name: 'JavaScript', image: javascriptLogo },
  { name: 'C', image: cLogo },
  { name: 'Java', image: javaLogo },
  { name: 'PostgreSQL', image: postgresqlLogo },
  { name: 'Git', image: gitLogo },
  { name: 'GitHub', image: githubLogo },
  { name: 'Android Studio', image: androidStudioLogo },
]

useHead({
  title: 'Kristoffer Deocareza | Tech Stack',
})

useSeoMeta({
  description: 'Browse the programming languages, tools, and technologies in Kristoffer Deocareza\'s tech stack.',
  ogTitle: 'Kristoffer Deocareza | Tech Stack',
  ogDescription: 'Discover the languages and developer tools Kristoffer Deocareza works with.',
})
</script>

<template>
  <main>
    <SiteNavigation page-title="TECHSTACK" />

    <section class="techstack-layout" aria-label="Tech stack">
      <article
        v-for="technology in technologies"
        :key="technology.name"
        class="techstack-card card bg-secondary text-secondary-content shadow-sm"
      >
        <img
          class="techstack-logo"
          :class="{
            'techstack-logo-css': technology.name === 'CSS',
            'techstack-logo-small': ['C', 'Git', 'GitHub', 'PostgreSQL'].includes(technology.name),
            'techstack-logo-android-studio': technology.name === 'Android Studio',
          }"
          :src="technology.image"
          :alt="`${technology.name} logo`"
        >
        <h2>{{ technology.name }}</h2>
      </article>
    </section>
  </main>
</template>
