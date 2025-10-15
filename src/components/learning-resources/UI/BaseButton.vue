<template>
    <button :class="mode">
    <!-- <base-button mode="flat"></base-button> -->
     <slot></slot>
    </button>
</template>

<script>
export default {
    props: ['mode']
}
</script>

<style scoped>
button{
    padding: 0.75 rem 1.5 rem;
    font-family: inherit;
    background-color: #3a0061;
    border: 1px solid #3a0061;
    color: white;
    cursor: pointer;
}

button:hover,
button:active {
    background-color: #270041;
    border-color: #270041;
}
.flat:hover,
.flat:active{
    background-color: #edd2ff;
}

</style>