<template>
    <div class="blog-post">
        <p>
                {{ message }}
        </p>
        <h2>{{ id }} - {{ blogPostTitle }}</h2>
        <h4>{{ blogPostContent }}</h4>

    </div>
</template>

<script setup>
import { ref } from 'vue';

let message = ref('This is the BlogPost component.')

let props = defineProps(['id','blogPostTitle','blogPostContent'])
/*defineProps({
    id: Number,
    blogPostTitle: String,
    blogPostContent: String
})*/
console.log(props.id)
</script>

<style scoped>
.blog-post{
    background-color: aqua;
    padding: 10px;
    margin-bottom: 10px;
}
</style>