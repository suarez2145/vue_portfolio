<template>
 <section class="about-cont-wrapper">
    <div class="about-container">
        <div class="txt-img-wrapper">
            <div class="description-cont">
                <h1 class="title">Exxon <br/> Suarez</h1>
                <h2 class="sub-title">Software Developer</h2>
            </div>
            <img class="fam-pic-cont" src="/src/assets/family_pic_final_no_bg.png" height="100%" width="auto"/>
        </div>
    </div>
 </section>
</template>

<script setup>

    import { defineProps, watch } from 'vue';
    const props = defineProps({
        isAboutOpen: {
        type: Boolean,
        required: true,
    }
    })




    watch(() => props.isAboutOpen, (newValue) => {
        if (newValue) {
            console.log(newValue)
        }
    })


</script>

<style scoped>

.about-cont-wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
    height: 100%;
}

.about-container {
    width: 100%;
    height: 100%;
}

.description-cont {
    padding: 10px;
    align-self: center;
}

.txt-img-wrapper {
    height: 100%;
    display: flex;
    flex-direction: column;
    overflow: hidden;
}

.fam-img-wrapper {
    flex: 2;
    align-self: center;
}

.title {
    font-weight: var(--txt-wght-heavy);
    margin-bottom: 0;
    margin-top: 0;
    font-size: var(--title-size);
    line-height: var(--title-line-hght);
    text-shadow: 4px 4px 0px black;
    color: var(--yellow-main);
}

.sub-title {
    margin-top: 0;
    margin-bottom: 0;
    font-size: var(--subtitle-size);
    padding-left: 25px;
    text-shadow: 4px 4px 0px black;
    color: var(--yellow-main);
    line-height: var(--sub-title-line-hght);
}

.fam-img-wrapper img {
    display: block;
}

.fam-pic-cont {
    object-fit: contain;
}

/* large phones tablet */
/* Mobile + Tablet: ensure about titles fit when open and center subtitle */
@media (max-width: 899px) {
    .txt-img-wrapper {
        height: 100%;
    }
    .description-cont {
        /* reduce horizontal padding so the title can stretch wider */
        padding: 6px 6px;
        text-align: center; /* center title and subtitle */
    }
    .title {
        /* scale down on small screens so it fits within the about-container */
        font-size: 9vh;
        line-height: 0.95;
    }
    .sub-title {
        /* keep it clearly smaller than the title on mobile */
        font-size: 4.8vh;
        padding-left: 0; /* remove left indent on mobile */
        text-align: center; /* explicitly center the subtitle */
        line-height: 1.05;
    }
    /* make the image a bit smaller on mobile */
    .fam-pic-cont {
        height: 35vh; /* reduce visual footprint under the title */
        max-height: 35vh;
        width: auto;
        display: block;
        margin: 8px auto 0;
        object-fit: contain;
    }
}

/* large phones tablet */
@media (min-width: 576px) { 

}

@media (min-width: 900px) {
    .sub-title {
        line-height: unset;
    }
}


</style>