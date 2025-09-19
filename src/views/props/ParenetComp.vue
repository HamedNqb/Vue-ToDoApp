<script setup>

import { ref } from 'vue';
import ChildComp from './ChildComp.vue';
const parentMessage = ref("Hello from Parent Component");


const handleChange = (newMessage) => {
  parentMessage.value = newMessage;
};
</script>

<template>
  <div>
    <h1>Parent Component</h1>
    <p>Message: {{ parentMessage }}</p>
    <button @click="handleChange('byebye')">parent</button>
    <!-- <ChildComp v-bind:message="parentMessage" /> -->
    <ChildComp v-on:tagheer="handleChange" />
  </div>
</template>
