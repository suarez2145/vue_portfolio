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
    writing-mode: vertical-lr;
    display: flex;
    justify-content: center;
    align-items: center;
    transform: translateX(10px);
    width: 100%;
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

</style>