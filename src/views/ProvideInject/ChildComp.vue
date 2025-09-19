<script setup>
import { inject } from 'vue';
const themeColor = inject("theme")

const counter = inject("counter123")
</script>

<template>

  <div>
    <h1 :style="{ color: themeColor }">This is Child Component</h1>
    <p :style="{ color: themeColor }">The theme color is : {{ themeColor }}</p>
  </div>

  <button @click="counter++">Counter : {{ counter }}</button>
</template>
