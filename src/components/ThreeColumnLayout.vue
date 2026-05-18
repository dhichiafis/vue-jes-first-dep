<script>
import AppContent from './AppContent.vue';
import AppLogo from './AppLogo.vue';
import AppWidget from './AppWidget.vue';
import Navigation from './Navigation.vue';

</script>
<template>
    <div class="first">
        <div class="left-side">
            <slot name="left-side">

            </slot>
        </div>
        <div class="center-side">
            <slot name="center-side">

            </slot>
        </div>
        <div class="right-side">
            <slot name="right-side">

            </slot>
        </div>
    </div>
</template>
<style lang="css">
 .first {
    display: flex;
    flex-direction: row;
 }
 .left-side {
    display: flex;
    flex-direction: column;
    width: 20%;
 }
 .center-side {
    display: flex;
    flex-direction: column;
    width: 60%;
 }
 .right-side {
    display: flex;
    flex-direction: column;
    width: 20%;
 }

</style>