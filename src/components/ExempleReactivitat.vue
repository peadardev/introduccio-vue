<template>
  <section class="card">
    <h2>variables reactives</h2>
    <p>{{ name }}</p>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue';
const name = ref<string>('John');
setTimeout(() => {
  name.value = 'Alice';
}, 2000);
</script>

<style scoped>
.card {
  padding: 2rem;
  border: 2px solid lightyellow;
  border-radius: 1rem;
}
</style>
