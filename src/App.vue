<template>
  <h1>Message: {{ message }}</h1> 
  <div style="background-color: orange; padding-left: 10px;">
    <ComponentA></ComponentA>
  </div>
</template>

<script setup>
import { ref, provide, readonly } from 'vue';
import ComponentA from './ComponentA.vue';

let message = ref('Hello, Provide/inject!')

let count = ref(0)
provide('read-only-count', readonly(count))

function updateMessage(){
  message.value= 'Hello, UPDATE'
}

provide('msg', {message, updateMessage})

</script>

<style lang="scss" scoped>

</style>