<script setup lang="ts">
import microsoftCertificate from '../images/microsoft-office-specialist-word-associate-microsoft-365-apps.png'
import networkingCertificate from '../images/networking-basics.png'
import pythonCertificate from '../images/python-essentials-1.1.png'

const certificates = [
  {
    name: 'Python Essentials',
    image: pythonCertificate,
    link: 'https://www.credly.com/badges/d8a4859e-6f91-4467-8425-bc45ed11a3dd/public_url',
  },
  {
    name: 'Networking Basics',
    image: networkingCertificate,
    link: 'https://www.credly.com/badges/0d7b6b0c-a79e-4d8c-8da8-83ddfdbaadca/public_url',
  },
  {
    name: 'Microsoft Office Word',
    image: microsoftCertificate,
    link: 'https://www.credly.com/badges/04654537-5b88-449b-8b86-f7bd6767037b/public_url',
  },
]
</script>

<template>
  <main>
    <SiteNavigation page-title="CERTIFICATIONS" />

    <section class="certgrid" aria-label="Certifications">
      <a
        v-for="certificate in certificates"
        :key="certificate.name"
        class="certificate-card"
        :href="certificate.link"
        target="_blank"
        rel="noopener noreferrer"
      >
        <h1>{{ certificate.name }}</h1>
        <img :src="certificate.image" :alt="`${certificate.name} certificate`">
      </a>
    </section>
  </main>
</template>
