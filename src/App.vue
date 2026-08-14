<script setup>
import SiteHeader from './components/SiteHeader.vue'
import HeroSection from './components/HeroSection.vue'
import IntroSection from './components/IntroSection.vue'
import DishesSection from './components/DishesSection.vue'
import QuoteSection from './components/QuoteSection.vue'
import SpaceSection from './components/SpaceSection.vue'
import ReserveSection from './components/ReserveSection.vue'
import SiteFooter from './components/SiteFooter.vue'

const dishes = [
  { number: '01', name: '山野时蔬', description: '炙烤 · 菌菇 · 油醋汁', image: 'https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=1200&q=85', alt: '时令鲜蔬料理', featured: true },
  { number: '02', name: '海盐蒸鲜鱼', description: '当日渔获 · 陈皮 · 葱油', image: 'https://images.unsplash.com/photo-1559847844-5315695dadae?auto=format&fit=crop&w=800&q=85', alt: '清蒸海鱼料理' },
  { number: '03', name: '柴火焖香饭', description: '五常米 · 腊味 · 时蔬', image: 'https://images.unsplash.com/photo-1600891964092-4316c288032e?auto=format&fit=crop&w=800&q=85', alt: '精致中式主食' },
]
</script>

<template>
  <div class="announcement"><span>今日营业 11:00 — 22:00</span><a href="#reserve">在线订座 →</a></div>
  <SiteHeader />
  <main id="top"><HeroSection /><IntroSection /><DishesSection :dishes="dishes" /><QuoteSection /><SpaceSection /><ReserveSection /></main>
  <SiteFooter />
</template>
