<script setup>
import BaseLayout from './BaseLayout.vue';
import Child from './Child.vue';
import {ref,} from 'vue'
import ThreeColumnLayout from './ThreeColumnLayout.vue';
import AppLogo from './AppLogo.vue';
import AppContent from './AppContent.vue';
import AppWidget from './AppWidget.vue';
import AppFooter from './AppFooter.vue';
import Navigation from './Navigation.vue';

const count=ref(0);

function incrementCounter(){
    count.value++;
}
</script>
<template>
    <ThreeColumnLayout>
        <template #left-side>
            <AppLogo>
                <template #logo>
                    <h1>this is the logo section</h1>
                </template>
            </AppLogo>
            <Navigation>
                <template #navigation>
                    <p>this the navigation</p>
                    <p>thsi is the description of navigation and walking with me </p>
                </template>
            </Navigation>
        </template>
        <template #center-side>
            <AppContent>
                <template #content>
                    <p>this isthe content</p>
                    <p>this isthe content</p>
                    <p>this isthe content</p>
                    <p>this isthe content</p>
                    <p>this isthe content</p>
                    <p>this isthe content</p>
                    <p>this isthe content</p>
                    <p>this isthe content</p>
                </template>
            </AppContent>
            <AppContent>
                <template #content>
                    <p>this is calling of sinners come home </p>
                    <p>the content of reusability</p>
                </template>
            </AppContent>
        </template>
        <template #right-side>
            <AppWidget>
                <template #widget>
                    <p>this is hte widget</p>
                    <p>this isthe forutuing of widget</p>
                </template>
            </AppWidget>
            <AppWidget>
                <template #widget>
                    <p>thsi sth widget</p>
                    <h3>thsi isteh stroy of jesus</h3>
                </template>
            </AppWidget>
            <AppFooter>
                <template #footer>
                    <h4>thsi isthe story of jesus</h4>
                </template>
            </AppFooter>
        </template>
    </ThreeColumnLayout>
</template>