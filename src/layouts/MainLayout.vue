<template>
    <div class="main-layout-wrapper">
        <div class="main-container" :class="`open-${openPanelName}`">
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


.is-open {
    width: 100% !important;
    cursor: default;
    height: 100% !important;
}

.neg-marg {
    margin-left: -30px;
}


.main-layout-wrapper {
    height: unset;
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
    height: 20%;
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
    height: 20%;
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
    height: 20%;
}

/* Mobile-first / small screens: stack sections vertically and make the open one take most of the viewport height */
@media (max-width: 899px) {
    .main-layout-wrapper {
        height: 100vh;
        width: 100%;
        display: flex;
    }
    .main-container {
        width: 100%;
        height: 100vh;
        display: flex;
        flex-direction: column;
        overflow: hidden;
    }

    /* Ensure sections are full width and animate height on mobile */
    .section-about,
    .section-stack,
    .section-contact {
        width: 100%;
        height: 20vh; /* closed state ~20% of viewport height each */
        transition: height 0.4s ease-in-out;
        margin-left: 0; /* undo horizontal overlap on mobile */
    }

    /* Subtle vertical overlap (visual only) to mimic stacked cards */
    .section-stack:not(.is-open),
    .section-contact:not(.is-open) {
        margin-top: -10px; /* create the tucked-under effect without changing declared heights */
    }

    /* Ensure bottom-left corner rounds on all sections to match right side on mobile */
    .section-about,
    .section-stack,
    .section-contact {
        border-bottom-left-radius: 2%;
    }

    /* When a panel is open, give it the remaining space (100vh - 2 * 20vh = 60vh) */
    .is-open {
        height: calc(100vh - 40vh) !important; /* ~60vh */
        width: 100% !important;
        margin-top: 0; /* default: remove the visual overlap when a section is open */
    }

    /* When Stack or Contact is open, add extra tuck-under so it slips beneath the previous card */
    .section-stack.is-open,
    .section-contact.is-open {
        margin-top: -20px;
    }

    /* Compensate vertical overlaps so Contact reaches the bottom of the viewport while keeping overlap */
    /* About open: two overlaps active (-20px total) */
    .open-about .section-contact {
        height: calc(20vh + 20px) !important;
    }
    /* Stack open: open Stack (-20px) + closed Contact (-10px) = -30px total */
    .open-stack .section-contact {
        height: calc(20vh + 30px) !important;
    }
    /* Contact open: closed Stack (-10px) + open Contact (-20px) = -30px total */
    .open-contact .section-contact.is-open {
        height: calc(100vh - 40vh + 30px) !important;
    }

    /* Maintain horizontal overlap when contact is open on mobile */
    .neg-marg {
        margin-left: 0 !important;
    }
}

@media (min-width: 576px) { 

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
        height: 100%;
    }

    .section-stack {
        display: flex;
        align-items: center;
        justify-content: center;
        margin-left: -30px;
        width: 20%;
        height: 100%;
    }

    .section-contact {
        width: 20%;
        display: flex;
        align-items: center;
        margin-left: -30px;
        height: 100%;
    }
}

</style>