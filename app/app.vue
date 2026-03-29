<script setup lang="ts">
const { locale, locales } = useI18n()
const localeProperties = computed(() => locales.value.find(l => l.code === locale.value))

const head = useLocaleHead({
  seo: true
})

useHead(() => ({
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' },
    ...(head.value.meta || [])
  ],
  link: [
    { rel: 'icon', href: '/favicon.ico' },
    ...(head.value.link || [])
  ],
  htmlAttrs: head.value.htmlAttrs
}))

const title = 'Nuxt Starter Template'
const description = 'A production-ready starter template powered by Nuxt UI. Build beautiful, accessible, and performant applications in minutes, not hours.'

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  ogImage: 'https://ui.nuxt.com/assets/templates/nuxt/starter-light.png',
  twitterImage: 'https://ui.nuxt.com/assets/templates/nuxt/starter-light.png',
  twitterCard: 'summary_large_image'
})
</script>

<template>
  <UApp :dir="(localeProperties?.dir as 'ltr' | 'rtl')">
    <SharedHeader />
    <UMain>
      <NuxtPage />
    </UMain>
    <SharedFooter />
  </UApp>
</template>
