<script setup>

import { provide, ref } from 'vue';
import ChildComp from './ChildComp.vue';
const themeColor = ref("blue")
provide("theme",themeColor)

const counter = ref(0)
provide("counter123",counter)

</script>

<template>
<ChildComp />
</template>
