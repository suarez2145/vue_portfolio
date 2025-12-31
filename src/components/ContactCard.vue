<template>
    <div class="contact-cont-wrapper">
        <Transition name="fade">
            <div v-show="props.isContactOpen" class="open-contact-title">
                <h1>
                    Another Test
                </h1>
            </div>
        </Transition>
        <Transition name="fade">
            <div v-show="!props.isContactOpen" class="closed-contact-title">
                <h1 class="contact-txt">Contact</h1>
            </div>
        </Transition>
    </div>
</template>

<script setup>

import { defineProps, watch, ref } from 'vue';

    const props = defineProps({
        isContactOpen: {
            type:Boolean,
            required:true
        }
    })

    watch(() => props.isContactOpen, (newValue) => {
        console.log(newValue)
        if (newValue) {
            console.log(newValue)
        }
    })

</script>

<style scoped>
.contact-cont-wrapper {
    /* height: 100%; */
    width: 100%;
}

.closed-contact-title {
    display: flex;
    justify-content: center;
    align-items: center;
    transform: translateX(10px);
    width: 100%;
    height: 20%;
}

.closed-contact-title h1 {
    margin: 0;
}

.contact-txt {
    font-size: 22vh;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@media (min-width: 576px) { 
    .closed-contact-title {
        writing-mode: vertical-lr;
    }
}

/* Mobile + Tablet: fix sizing and centering for closed title */
@media (max-width: 899px) {
    .contact-cont-wrapper {
        height: 100%;
        width: 100%;
    }
    .closed-contact-title {
        transform: none; /* remove horizontal nudge that pushes off-center */
        writing-mode: horizontal-tb; /* keep horizontal text on small screens */
        justify-content: center;
        align-items: center;
        text-align: center;
        height: 100%;
        width: 100%;
        overflow: hidden;
        padding: 0;
    }
    .closed-contact-title h1,
    .contact-txt {
        margin: 0;
    }
    .contact-txt {
        font-size: 11vh; /* reduced per request */
        line-height: 1;
    }
}

</style>