<script setup>
import { onMounted, ref } from 'vue';

let title = ref('')
let description =ref('')
let author = ref('')
let dateStart = ref('')
let dateEnd = ref('')
let dateTextStart = ref('')

onMounted(async () => {
const response = await fetch('/src/assets/data.json')
const data = await response.json()

title.value = data.title
description.value = data.description
author.value = data.author
dateStart.value = data.dateStart
dateEnd.value = data.dateEnd
dateTextStart.value = data.dateTextStart

if (dateTextStart.value !== null) {
    dateStart.value = dateTextStart.value
}

})





</script>

<template>
<h1>{{title}}</h1>
<h2>{{ description }}</h2>

<span>{{ dateStart }}</span>
<br>
<span>{{ dateEnd }}</span>

</template>

<style scoped>

</style>