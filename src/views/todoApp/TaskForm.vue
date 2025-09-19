<script setup>
import { ref } from 'vue';
const newTask = ref('');
const emit = defineEmits(['add-task']);
</script>
<template>
  <form @submit.prevent="emit('add-task',newTask); newTask=''"  class="task-form">
    <input v-model="newTask"  placeholder="Add a new task" />
    <button  type="submit">Add Task</button>
  </form>
</template>

<style scoped>
.task-form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.task-form input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.task-form button {
  padding: 10px 20px;
  border: none;
  background-color: #28a745;
  color: white;
  border-radius: 4px;
  cursor: pointer;
}

.task-form button:hover {
  background-color: #218838;
}
</style>
