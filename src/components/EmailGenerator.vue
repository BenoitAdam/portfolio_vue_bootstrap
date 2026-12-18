<template>
  <a class="contact-email" :href="`mailto:${email}`">
    <i class="fa-solid fa-envelope-open-text" aria-hidden="true"></i>{{ email }}
  </a>
</template>

<script setup>
const user = 'adam050986'
const domain = 'yahoo'
const tld = 'fr'

const email = `${user}@${domain}.${tld}`
</script>
