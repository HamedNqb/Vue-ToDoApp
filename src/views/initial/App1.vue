<!-- <script setup>
import { ref } from 'vue';

const imgUrl = ref("https://picsum.photos/150")
const classTitle = ref(false)
</script>

<template>
  <img v-bind:src="imgUrl" alt="s">
  <button v-bind:class="classTitle ? 'red' : 'blue'">click</button>
</template> -->

<!-- ////////////////////////////////////////// -->

<!-- <script setup>
import { ref } from 'vue';

const name = ref("");
const isChecked = ref(false);

</script>

<template>

 <input type="text" v-model="name" placeholder="نام را وارد کن">
<p>نام شما: {{name}}</p>

<input type="checkbox" v-model="isChecked">
<p>وضعیت چک باکس: {{isChecked ? "فعال" : "غیرفعال"}}</p>
</template> -->

<!-- ///////////////////////////////////////////// -->

<!-- <script setup>
import { ref } from 'vue';
const isLogin = ref(false);
</script>

<template>
  <div id="app">
    <div v-if="isLogin">
      <h1>خوش آمدید کاربر عزیز</h1>
      <button @click="isLogin = false">خروج از حساب کاربری</button>
    </div>
    <div v-else>
      <h1>لطفا وارد حساب کاربری خود شوید</h1>
      <button @click="isLogin = true">ورود به حساب کاربری</button>
    </div>
  </div>
</template> -->

<!-- ///////////////////////////////////////////// -->

<!-- <script setup>
 const items = ["item 1", "item 2", "item 3", "item 4"];
 </script>

<template>
  <div id="app">
    <ul>
      <li v-for="(item, index) in items" :key="index">{{ item }}</li>
    </ul>
  </div>
</template> -->

<!-- ///////////////////////////////////////////// -->

<!-- <script setup>
import { ref } from 'vue';

const count = ref(0);

function increment() {
  count.value++;
}
function decrement() {
  count.value--;
}
</script>

<template>
  <div id="app">
    <p>Count: {{ count }}</p>
    <button v-on:click="increment">Increase</button>
    <button @click="decrement">Decrease</button>
  </div>
</template> -->

<!-- ///////////////////////////////////////////// -->

<script setup>
import { ref } from 'vue';
const name = ref("");

function handleSubmit() {

  alert(`نام کاربری: ${name.value}`);
}
</script>


<template>
  <form @submit.prevent="handleSubmit">
    <label for="username">نام کاربری:</label>
    <input v-model="name" type="text" id="username" name="username" required>

    <button type="submit">ثبت نام</button>
  </form>
</template>
