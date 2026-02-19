<script setup>
import { ref, onMounted } from 'vue'
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import Cursor from './components/Cursor.vue'

const isTouchDevice = ref(false)

onMounted(() => {
  isTouchDevice.value =
    'ontouchstart' in window ||
    navigator.maxTouchPoints > 0
})
</script>

<template>
  <div class="min-h-screen flex flex-col bg-[var(--color-bg)] text-white font-sans">

    <!-- Cursor personalizado (solo desktop) -->
    <Cursor v-if="!isTouchDevice" />

    <!-- Header fijo -->
    <Header />

    <!-- Contenido dinámico -->
    <main class="flex-grow pt-20">
      <router-view />
    </main>

    <!-- Footer -->
    <Footer />

  </div>
</template>
