<script setup>
const $props=defineProps(['title','counter'])
const $emits=defineEmits(['increment'])
function incrementCounter(){
    $emits("increment")
}
</script>
<template>
    <h2>this is the child</h2>
    <h1>{{ $props.title }}</h1>
    <h4>{{ $props.counter }}</h4>
    <button class="mybutton" @click="incrementCounter">increment counter</button>

</template>
<style lang="css">
.mybutton {
    padding: 12px;
    background-color: black;
    text-align: center;
    color: white;
    border-radius: 20px;
    
}

</style>