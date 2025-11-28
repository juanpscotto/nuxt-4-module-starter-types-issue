<template>
  <div>
    Nuxt module playground!
    <NavigationComponent>
      <template #content="{ data }">
        <ul>
          <li
            v-for="item in data"
            :key="item.id"
          >
            {{ item.name }}
          </li>
        </ul>
      </template>
    </NavigationComponent>
  </div>
</template>

<script setup lang="ts">
</script>
