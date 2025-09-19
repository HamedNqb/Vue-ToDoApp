<script setup>
import { provide, reactive } from 'vue';
import TaskForm from './Taskform.vue';
import TaskList from './TaskList.vue';
import { watch } from 'vue';
import { onMounted } from 'vue';

const tasks = reactive([]);

function addTask(task) {
  tasks.push({ text: task, completed: false });
}

function removeTask(index) {
  tasks.splice(index, 1);
}
function toggleTaskCompletion(index) {
  tasks[index].completed = !tasks[index].completed;
}

provide('removeTask', removeTask);
provide('toggleTaskCompletion', toggleTaskCompletion);


watch(tasks, (newTasks) => {
  localStorage.setItem("tasks", JSON.stringify(newTasks));
}, { deep: true });

onMounted(() => {
  const saved = localStorage.getItem("tasks");
  if (saved) {
    const parsed = JSON.parse(saved);
    
    tasks.splice(0, tasks.length, ...parsed);
  }
});

</script>
<template>
  <main>

    <div class="app-container">
      <h1>To Do App</h1>

      <TaskForm @add-task="addTask" />
      <TaskList v-bind:tasks="tasks" />
    </div>
  </main>
</template>


<style scoped>
main {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  font-family: Arial, sans-serif;
  background-color: #ffffff;
  min-height: 100vh;

}

.app-container {
  background: #f0f0f0;
  padding: 20px;
  margin: 40px 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  max-width: 400px;
}

h1 {
  color: #333;
  text-align: center;
}
</style>
