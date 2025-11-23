<template>
    <div  class="stack-cont-wrapper">
        <div v-show="props.isStackOpen" class="open-stack-title">
            <h1>
                Last Test
            </h1>
        </div>
        <div v-show="!props.isStackOpen" class="closed-stack-title">
            <h1 class="stack-txt">Stack</h1>
        </div>
    </div>
</template>

<script setup>

    import { defineProps, watch } from 'vue';
    const props = defineProps({
        isStackOpen: {
        type: Boolean,
        required: true,
    }
    })


    watch(() => props.isStackOpen, (newValue) => {
        console.log(newValue)
        if (newValue) {
            console.log(newValue)
        }
    })


</script>

<style scoped>

.stack-cont-wrapper {
    height: 100%;
}

.closed-stack-title {
    writing-mode: vertical-lr;
    width: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100%;
    transform: translateX(10px);
}

.stack-txt {
    font-size: 29vh;
}
</style>