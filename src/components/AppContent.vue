<script setup>
import { ref } from 'vue';

const $props=defineProps(['content'])
</script>
<template>
    <div class="container"> 
        <slot name="content">
            
        </slot>
    </div>
</template>
<style lang="css">
    .container{
        border-radius: 20px;
        padding: 8px;
        border: 1px solid black;
    }
</style>