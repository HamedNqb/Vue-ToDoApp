<script setup>
import { reactive , computed } from 'vue';

const numbers = reactive([1, 2, 3, 4, 5]);

const sumOfEvenNumbers1 = computed(() => {
  let sum = 0;
numbers.forEach((num) => {
    if (num % 2 === 0) {
      sum += num;
    }
  });
  return sum;
});

const sumOfEvenNumbers2 = computed(() => {
  let sum = 0;
  numbers.map((num) => {
    if (num % 2 === 0) {
      sum += num;
    }
  })
  return sum;
})

</script>

<template>
  <div>
    <h1>Numbers are : {{ numbers }}</h1>
    <p>Sum of the even numbers are : {{ sumOfEvenNumbers1 }} </p>
    <p>Sum of the even numbers are : {{ sumOfEvenNumbers2 }} </p>
    <button @click="numbers.push(numbers.length + 1)">Add Number</button>
  </div>
</template>
