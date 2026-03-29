<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui'


const localePath = useLocalePath()
const { t } = useI18n()

const items = computed<NavigationMenuItem[]>(() => [{
    label: t('home'),
    to: localePath('/'),
    icon: 'i-lucide-book-open'
}, {
    label: t('about-us'),
    to: localePath('about-us'),
    icon: 'i-lucide-box'
},
{
    label: t('contact-us'),
    icon: 'i-simple-icons-figma',
    to: localePath('contact-us')
}
])
</script>

<template>
    <UHeader>
        <template #title>
            {{ $t('logo') }}
        </template>

        <UNavigationMenu :items="items" />

        <template #right>
            <SharedLocaleSwitcher />
            <UColorModeButton />
        </template>

        <template #body>
            <UNavigationMenu :items="items" orientation="vertical" class="-mx-2.5" />
        </template>
    </UHeader>
</template>
