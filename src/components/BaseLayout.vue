<script setup>
const $emits=defineEmits(['increment']);
const $props=defineProps(['counter','title']);

function incrementCounter(){
    $emits('increment')
}
</script>
<template>
    <div class="container">
        <slot name="header">

        </slot>
    </div>
</template>
<style lang="css">
    .mybutton {
        background-color: black;
        color: white;
        padding: 12px;
        border-radius: 20px;
    }
    .container{
        margin-bottom: 12px;
        padding: 8px;
        border-radius: 20px 20px ;
        border: 0.5px black solid;
    }

</style>