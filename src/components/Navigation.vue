<script setup>
</script>
<template>
    <div class="container">
        <slot name="navigation"></slot>
    </div>
</template>
<style lang="css">
    .container {
        display: flex;
        padding: 8px;
        border-radius: 20px;
        border: 1px solid black;
    }
</style>