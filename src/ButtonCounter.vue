<template>
    <div>
        <button @click="counter++">You clicked me {{ counter }} amount of times!</button>
    </div>
</template>

<script setup>
import { ref } from 'vue';
let counter = ref(0)
</script>

<style lang="scss" scoped>
button {
  background-color: #4f46e5;
  color: #fff;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 10px;
  transition: all 0.2s;
}

button:hover {
  background-color: #4138d9;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}
</style>