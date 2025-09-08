<script setup>
// defineProps(['message']);

const bedeBehesh = defineEmits(['tagheer']);
</script>


<template>
  <div>
    <h1>Child Component</h1>
    <!-- <p>Message from Parent: {{ message }}</p> -->
  <hr>
    <button @click="bedeBehesh('tagheer', 'Hello from Child Component')">Update</button>
  </div>
</template>
