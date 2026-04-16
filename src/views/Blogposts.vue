<template>
    <div class="blog-posts-layout">
        <aside>
            <BlogPostList></BlogPostList>
        </aside>
        <main class="blog-posts-content-with-sidebar">
            <router-view class="blog-post-content"></router-view>
            <router-view name="sidebar"></router-view>
        </main>
    </div>
</template>

<script setup>
import BlogPostList from '@/components/BlogPostList.vue';

</script>

<style lang="scss" scoped>
.blog-posts-layout {
    display: flex;
    gap: 1rem;
}
.blog-posts-list {
    flex: 0 0 25%
}

.blog-posts-content-with-sidebar{
    display: flex;
    flex: 0 0 75%;
    
    .blog-post-content {
        flex: 1;
    }
}
</style>