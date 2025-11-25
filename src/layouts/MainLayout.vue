<template>
    <div class="main-layout-wrapper">
        <div class="main-container">
            <section class="section-about" :class="openPanelName === 'about' ? 'is-open' : '' " ref="aboutDiv">
                <about-card :is-about-open="aboutPanelOpen"  @click="togglePanel('about')" />
            </section>
            <section class="section-stack" :class="openPanelName === 'stack' ? 'is-open' : '' " ref="stackDiv">
                <stack-card :is-stack-open="stackPanelOpen" @click="togglePanel('stack')"/>
            </section>
            <section class="section-contact" :class="openPanelName === 'contact' ? 'is-open neg-marg' : '' " ref="contactDiv">
                <contact-card :is-contact-open="contactPanelOpen" @click="togglePanel('contact')"/>
            </section>
        </div>
    </div>
</template>

<script setup>
import { ref, watch, computed } from 'vue'
import AboutCard from '../components/AboutCard.vue';
import ContactCard from '../components/ContactCard.vue';
import StackCard from '../components/StackCard.vue';


const openPanelName = ref('about')


const togglePanel = (currPanel) => {
    openPanelName.value = currPanel
}

const aboutPanelOpen = computed(() => {
    return openPanelName.value === 'about'
})

const stackPanelOpen = computed(() => {
    return openPanelName.value === 'stack'
})

const contactPanelOpen = computed(() => {
    return openPanelName.value === 'contact'
})

</script>

<style>
.main-layout-wrapper {
    height: 100%;
    width: 100%;
    display: flex;
    margin: 0;
    padding: 0;
}

.section-about {
    z-index: 15;
    min-width:0;
    background:#246EB9;
    border-top-right-radius: 2%;
    border-bottom-right-radius: 2%;
    box-shadow: black 3px 2px;
    cursor: pointer;
    transition: width 0.5s ease-in-out;
}

.section-stack {
    z-index: 10;
    min-width:0;
    background: #18A999;
    border-top-right-radius: 2%;
    border-bottom-right-radius: 2%;
    box-shadow: black 3px 2px;
    cursor: pointer;
    transition: width 0.5s ease-in-out;
}

.section-contact {
    z-index: 5;
    min-width:0;
    background: #EB8258;
    border-top-right-radius: 2%;
    border-bottom-right-radius: 1%;
    box-shadow: black 3px 2px;
    cursor: pointer;
    transition: width 0.5s ease-in-out;
}

.is-open {
    width: 100% !important;
    cursor: default;
}

.neg-marg {
    margin-left: -30px;
}

@media (min-width: 576px) { 

}

@media (min-width: 900px) {
    .main-container {
        width:100%;
        height:100%;
        display: flex;
        flex-direction: row;
        overflow: hidden;
    }

    .section-about {
        width: 20%;
    }

    .section-stack {
        display: flex;
        align-items: center;
        justify-content: center;
        margin-left: -30px;
        width: 20%;
    }

    .section-contact {
        width: 20%;
        display: flex;
        align-items: center;
        margin-left: -30px;
    }
}

</style>