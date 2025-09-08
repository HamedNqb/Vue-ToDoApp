<script setup>
import { ref } from 'vue';

const user = ref({ name: '', email: '' });
const users = ref([]);

function addUser() {
  if (user.value.name && user.value.email) {
    users.value.push({ ...user.value });
    user.value.name = '';
    user.value.email = '';
  }
}

function removeUser(index) {
  users.value.splice(index, 1);
}

</script>

<template>
  <div class="user-form">
    <h1>User Form</h1>
    <form @submit.prevent="addUser">
      <div>
        <label for="name">Name:</label>
        <input type="text" id="name" v-model="user.name" required />
      </div>
      <div>
        <label for="email">Email:</label>
        <input type="email" id="email" v-model="user.email" required />
      </div>
      <div v-if="!user.name || !user.email" style="color: red; margin-bottom: 10px;">
        <p>لطفا هر دو فیلد را تکمیل نمایید</p>
      </div>
      <button :disabled="!user.name || !user.email">Add User</button>
    </form>

    <h2>User List</h2>
    <ul>
      <li v-for="(user, index) in users" v-bind:key="index">
        {{ user.name }} - {{ user.email }}
        <button @click="removeUser(index)">Remove</button>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.user-form {
  max-width: 400px;
  margin: 0 auto;
  padding: 20px;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

h1,
h2 {
  text-align: center;
}

form div {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

input {
  width: 100%;
  padding: 8px;
  font-size: 16px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  padding: 10px 15px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:disabled {
  background-color: #ccc;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

li button {
  padding: 5px 10px;
  background-color: #e74c3c;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

li button:hover {
  background-color: #c0392b;
}
</style>
