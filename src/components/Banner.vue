<script setup>

defineProps({
    showMessage: Function,
    image: String,
    title: String
});

</script>

<template>

    <div>
       <div class="img-container">
        <img :src="image" :alt="title" width="400" />
       </div>
       <div>
        <button @click="showMessage">{{ title }}</button>
       </div> 
    </div>

</template>

<style scoped>

</style>