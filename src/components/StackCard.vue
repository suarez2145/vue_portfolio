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
    width: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    transform: translateX(10px);
    transition: width 0.5s ease-in-out;
    height: 20%;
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

@media (min-width: 576px) { 
    .closed-stack-title {
        writing-mode: vertical-lr;
    }
}

/* Mobile + Tablet: fix sizing and centering for closed title */
@media (max-width: 899px) {
    .stack-cont-wrapper {
        height: 100%; /* fill the section height (20vh when closed) */
    }
    .closed-stack-title {
        transform: none; /* remove horizontal nudge that pushes off-center */
        writing-mode: horizontal-tb; /* keep horizontal text on small screens */
        justify-content: center;
        align-items: center;
        text-align: center;
        height: 100%; /* take full height of the 20vh closed state */
        width: 100%;
        overflow: hidden; /* avoid accidental overflow */
        padding: 0;
    }
    .closed-stack-title h1,
    .stack-txt {
        margin: 0; /* prevent top/bottom margins from pulling text off-center */
    }
    .stack-txt {
        font-size: 11vh; /* scale text to the section height */
        line-height: 1;
    }
}
</style>