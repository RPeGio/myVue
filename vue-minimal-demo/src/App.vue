<template>
	<div id="app">
		<h1>Vue 演示项目</h1>
	</div>
	<button @click="increment">Count is :{{ counter }}</button>
	<p>{{ counter }}</p>
</template>

<script setup>
import { ref } from 'vue';

const counter = ref(0)

function increment() {
	counter.value++
}

</script>

<style>
#app {
	font-family: Avenir, Helvetica, Arial, sans-serif;
	text-align: center;
	color: #2c3e50;
	margin-top: 60px;
}
</style>