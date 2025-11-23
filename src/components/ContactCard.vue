<template>
    <div class="contact-cont-wrapper">
        <div v-show="props.isContactOpen" class="open-contact-title">
            <h1>
                Another Test
            </h1>
        </div>
        <div v-show="!props.isContactOpen" class="closed-contact-title">
            <h1>Contact</h1>
        </div>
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
}
</style>