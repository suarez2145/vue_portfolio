<template>
 <section class="about-cont-wrapper">
    <div class="about-container">
        <div class="txt-img-wrapper">
            <div class="description-cont">
                <h1 class="title">Exxon <br/> Suarez</h1>
                <h2 class="sub-title">Software Developer</h2>
            </div>
            <div class="fam-img-wrapper">
                <img src="/src/assets/family_pic_final_no_bg.png" height="100%" width="auto"/>
            </div>
        </div>
    </div>
 </section>
</template>

<script setup>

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

/* large phones tablet */
@media (min-width: 576px) { 

}

@media (min-width: 900px) {
    .sub-title {
        line-height: unset;
    }
}


</style>