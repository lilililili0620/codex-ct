<script setup>
defineProps({ dishes: { type: Array, required: true } })
</script>
<template><section id="menu" class="dishes"><div class="section-heading"><div><p class="eyebrow">THIS SEASON</p><h2>六月的味道</h2></div><a class="text-link" href="#reserve">查看完整菜单 <span>→</span></a></div><div class="dish-grid"><article v-for="dish in dishes" :key="dish.number" class="dish" :class="{ 'dish-featured': dish.featured }"><img :src="dish.image" :alt="dish.alt" /><div class="dish-label"><span>{{ dish.number }}</span><h3>{{ dish.name }}</h3><p>{{ dish.description }}</p></div></article></div></section></template>
