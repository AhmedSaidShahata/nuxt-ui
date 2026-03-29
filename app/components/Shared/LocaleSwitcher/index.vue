<script setup lang="ts">
const { locale, locales } = useI18n()
const switchLocalePath = useSwitchLocalePath()

const availableLocales = computed(() =>
  locales.value.map(l => ({
    label: l.name ?? l.code,
    to: switchLocalePath(l.code),
    active: locale.value === l.code,
    flag: l.code === 'en' ? '🇺🇸' : l.code === 'ar' ? '🇸🇦' : '🌐'
  }))
)

const currentLocale = computed(() =>
  availableLocales.value.find(l => l.active)
)
</script>

<template>
  <UDropdownMenu :items="availableLocales" :content="{ align: 'end' }">
    <UButton variant="ghost" color="neutral" :aria-label="currentLocale?.label ?? 'Language'"
      class="flex items-center gap-1.5 font-medium">
      <span class="text-sm  sm:inline">{{ currentLocale?.label }}</span>
      <UIcon name="i-lucide-chevron-down" class="size-3.5 opacity-60" />
    </UButton>
  </UDropdownMenu>
</template>
