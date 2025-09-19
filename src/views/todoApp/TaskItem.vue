<script setup>
import { inject } from 'vue';

defineProps(['task','index']);

const removeTask = inject('removeTask');
const toggleTaskCompletion = inject('toggleTaskCompletion');

</script>

<template>
  <li class="task-item">
    <span v-bind:class="{completed : task.completed }" @click="toggleTaskCompletion(index)">{{ task.text }}</span>
    <button @click="removeTask(index)" >Delete</button>
  </li>
</template>

<style scoped>
.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  border-bottom: 1px solid #ccc;
}
.task-item span {
  flex: 1;
}
.task-item button {
  padding: 5px 10px;
  border: none;
  background-color: #dc3545;
  color: white;
  border-radius: 4px;
  cursor: pointer;
}
.task-item button:hover {
  background-color: #c82333;
}

.task-item .completed {
  text-decoration: line-through;
  color: #888;
}
</style>
