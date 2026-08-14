<script setup>
import { ref } from 'vue'
const isMenuOpen = ref(false)
const closeMenu = () => { isMenuOpen.value = false }
</script>

<template>
  <header class="site-header">
    <a class="brand" href="#top" aria-label="山野食堂首页"><span>山野</span><small>SHAN YE</small></a>
    <button class="menu-toggle" aria-label="打开菜单" :aria-expanded="isMenuOpen" @click="isMenuOpen = !isMenuOpen"><i></i><i></i></button>
    <nav :class="{ open: isMenuOpen }" aria-label="主导航">
      <a href="#story" @click="closeMenu">关于我们</a><a href="#menu" @click="closeMenu">本季菜单</a><a href="#space" @click="closeMenu">餐厅空间</a><a class="nav-book" href="#reserve" @click="closeMenu">预订座位 <b>↗</b></a>
    </nav>
  </header>
</template>
