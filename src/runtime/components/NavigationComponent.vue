<script setup lang="ts">
import { computed } from '#imports'

export interface NavigationItem {
  id: number
  name: string
  path: string
}

const data = computed<NavigationItem[]>(() => {
  return [
    {
      id: 1,
      name: 'Home',
      path: '/',
    },
    {
      id: 2,
      name: 'About',
      path: '/about',
    },
  ]
})
</script>

<template>
  <slot
    name="content"
    :data="data"
  />
</template>

<style scoped>

</style>
