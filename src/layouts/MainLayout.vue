<template>
    <div class="main-layout-wrapper">
        <div class="main-container">
            <section class="section-about">
                <about-card/>
            </section>
            <section class="section-stack">
                <h1>Another Test</h1>
            </section>
            <section class="section-contact">
                <h1>Last Test</h1>
            </section>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue'
import AboutCard from '../components/AboutCard.vue';
</script>

<style>
.main-layout-wrapper {
    height: 100%;
    width: 100%;
    display: flex;
    margin: 0;
    padding: 0;
}
/* .main-container {
    width:100%;
    display: grid;
    grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr;
    grid-template-rows: 1fr;
    gap:10px;
    height:100%;
} */

.section-about {
    z-index: 2;
    background:#246EB9;
    grid-column: 1/5;
    grid-row:1/2;
    border-top-right-radius: 2%;
    border-bottom-right-radius: 2%;
    box-shadow: black 3px 2px;
}

.section-stack {
    z-index: 1;
    background: #18A999;
    grid-column: 2/6;
    grid-row:1/2;
    border-top-right-radius: 2%;
    border-bottom-right-radius: 2%;
    box-shadow: black 3px 2px;
}

.section-contact {
    z-index: 0;
    background: #EB8258;
    padding-right: 5px;
    grid-column: 3/7;
    grid-row:1/2;
    border-top-right-radius: 2%;
    border-bottom-right-radius: 1%;
    box-shadow: black 3px 2px;
    margin-right: 2px;
}

@media (min-width: 576px) { 

}

@media (min-width: 900px) {
    .main-container {
        width:100%;
        display: grid;
        grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr;
        grid-template-rows: 1fr;
        gap:10px;
        height:100%;
    }
}

</style>