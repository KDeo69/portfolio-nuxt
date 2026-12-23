<script setup lang="ts">
import { nextTick, ref } from 'vue'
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

type Certificate = (typeof certificates)[number]

const selectedCertificate = ref<Certificate | null>(null)
const certificateDialog = ref<HTMLDialogElement | null>(null)

useHead({
  title: 'Kristoffer Deocareza | Certifications',
})

useSeoMeta({
  description: 'View Kristoffer Deocareza\'s certifications in Python, networking, and Microsoft Office.',
  ogTitle: 'Kristoffer Deocareza | Certifications',
  ogDescription: 'Certifications earned by Kristoffer Deocareza.',
})

async function openCertificate(certificate: Certificate) {
  selectedCertificate.value = certificate
  await nextTick()
  certificateDialog.value?.showModal()
}

function closeOnBackdrop(event: MouseEvent) {
  const dialog = certificateDialog.value
  if (dialog && event.target === dialog) {
    dialog.close()
  }
}

function closeCertificate() {
  certificateDialog.value?.close()
}
</script>

<template>
  <main>
    <SiteNavigation page-title="CERTIFICATIONS" />

    <section class="certgrid" aria-label="Certifications">
      <button
        v-for="certificate in certificates"
        :key="certificate.name"
        class="certificate-card card bg-secondary text-secondary-content shadow-sm transition-transform hover:-translate-y-1 hover:shadow-lg"
        type="button"
        @click="openCertificate(certificate)"
      >
        <h1>{{ certificate.name }}</h1>
        <img :src="certificate.image" :alt="`${certificate.name} certificate`">
      </button>
    </section>

    <dialog
      ref="certificateDialog"
      class="certificate-dialog"
      aria-labelledby="certificate-dialog-title"
      @click="closeOnBackdrop"
      @close="selectedCertificate = null"
    >
      <article v-if="selectedCertificate" class="certificate-popup-card card w-full bg-base-100 shadow-sm">
        <button
          class="certificate-popup-close btn btn-circle btn-ghost"
          type="button"
          aria-label="Close certificate"
          @click="closeCertificate"
        >
          &times;
        </button>
        <figure class="certificate-popup-figure px-10 pt-10">
          <img
            :src="selectedCertificate.image"
            :alt="`${selectedCertificate.name} certificate`"
          >
        </figure>
        <div class="certificate-popup-body card-body items-center text-center">
          <h2 id="certificate-dialog-title" class="card-title justify-center">
            {{ selectedCertificate.name }}
          </h2>
          <a
            class="certificate-popup-redirect btn btn-primary"
            :href="selectedCertificate.link"
            target="_blank"
            rel="noopener noreferrer"
          >
            Check out
          </a>
        </div>
      </article>
    </dialog>
  </main>
</template>
