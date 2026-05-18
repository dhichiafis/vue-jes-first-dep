<script setup>


</script>

<template>
    <div class="container">
        <slot name="logo">
            <h1>This is teh app logo</h1>
        </slot>
        
    </div>
</template>
<style lang="css">

    .container {
        border: 1px solid black;
        border-radius: 20px;
        padding: 1px;
    }
</style>