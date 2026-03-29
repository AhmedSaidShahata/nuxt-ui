<script setup lang="ts">
const open = ref(false)
const props = defineProps<{ label: string }>()
</script>
<template>
  <UModal v-model:open="open" title="Modal with footer" description="This is useful when you want a form in a Modal."
    :ui="{ footer: 'justify-end' }">
    <UButton :label="props.label" color="neutral" variant="subtle" />

    <template #body>
      <slot />
    </template>

    <template #footer="{ close }">
      <UButton label="Cancel" color="neutral" variant="outline" @click="close" />
      <UButton label="Submit" color="neutral" />
    </template>
  </UModal>
</template>
