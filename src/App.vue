<script setup lang="ts">
import { ref } from "vue";
// import HelloWorld from "./components/HelloWorld.vue";

// const title = "Vite + Vue!!";

const count = ref(0);

const items = ["りんご", "バナナ", "みかん"];
</script>

<template>
  <!-- <div>
    <a href="https://vite.dev" target="_blank">
      <img src="/vite.svg" class="logo" alt="Vite logo" />
    </a>
    <a href="https://vuejs.org/" target="_blank">
      <img src="./assets/vue.svg" class="logo vue" alt="Vue logo" />
    </a>
  </div>
  <HelloWorld :msg="title" /> -->
  <div>
    <h2>カウンター: {{ count }}</h2>
    <p v-if="count >= 0">0以上です</p>
    <p v-else>マイナスです</p>

    <button @click="() => count++">+1</button>
    <button @click="() => count--">-1</button>
    <button @click="() => (count = 0)">リセット</button>

    <ul>
      <li v-for="(item, index) in items" :key="index">
        {{ item }}
      </li>
    </ul>
  </div>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
