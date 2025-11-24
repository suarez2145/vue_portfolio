<template>
    <div  class="stack-cont-wrapper">
        <Transition name="fade">
            <div v-show="props.isStackOpen" class="open-stack-title">
                <h1>
                    Last Test
                </h1>
            </div>
        </Transition>
        <Transition name="fade">
            <div v-show="!props.isStackOpen" class="closed-stack-title">
                <h1 class="stack-txt">Stack</h1>
            </div>
        </Transition>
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
    /* height: 100%; */
}

.closed-stack-title {
    writing-mode: vertical-lr;
    width: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    transform: translateX(10px);
    transition: width 0.5s ease-in-out;
}

.stack-txt {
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