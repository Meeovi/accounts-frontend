<template>
  <div>
    <v-btn class="footertotopbtn" title="To the Top of the Page" prepend-icon="fas fa-arrow-up" rounded="0"
      href="#mainSection">Back to Top</v-btn>
    <copyright />
  </div>
</template>

<script setup>
  import {
    useRoutePath
  } from '#shared/app/composables/routing/useRoutePath'
  import Newsletter from '~/components/blocks/Newsletter.vue'
  import copyright from '~/components/blocks/copyright.vue'

  const {
    $directus,
    $readItem,
  } = useNuxtApp()
  const {
    normalizeRoutePath
  } = useRoutePath()

  const toPath = (slug) => normalizeRoutePath(slug)

  const {
    data: about
  } = await useAsyncData('about', async () => {
    const resp = await $directus.request($readItem('navigation', '7'))
    return resp?.data || resp || {}
  })

  const {
    data: legal
  } = await useAsyncData('legal', async () => {
    const resp = await $directus.request($readItem('navigation', '8'))
    return resp?.data || resp || {}
  })

  const {
    data: company
  } = await useAsyncData('company', async () => {
    const resp = await $directus.request($readItem('navigation', '9'))
    return resp?.data || resp || {}
  })
</script>