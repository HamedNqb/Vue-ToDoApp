<template>
<div>
  <CardBox>

    <template #header>
      <h1>This is Header Slot</h1>
    </template>

    <template #footer>
      <h1>This is Footer Slot</h1>
    </template>
    
  </CardBox>

</div>
</template>

<script setup>
import CardBox from './CardBox.vue';
</script>
