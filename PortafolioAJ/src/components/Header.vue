<template>
<header class="fixed w-full top-0 left-0 z-50 px-6 md:px-12 py-3 flex items-center justify-between bg-[rgba(11,11,11,0.6)] backdrop-blur-sm border-b border-white/10">

    <!-- Logo + Nombre -->
    <RouterLink to="/" class="flex items-center gap-3">
      <img 
        :src="logo"
        alt="Angel Jherico Logo"
        class="h-12 w-auto object-contain"
      />

      <span class="font-title text-lg md:text-xl text-[var(--color-yellow)] tracking-wide">
        Angel Jherico
      </span>
    </RouterLink>

    <!-- Desktop Nav -->
    <nav class="hidden md:flex items-center space-x-10 font-sans text-sm">

      <NavLink text="Inicio" to="/" />
      <NavLink text="Sobre mí" to="/about" />
      <NavLink text="Proyectos" to="/projects" />
      <NavLink text="QA" to="/qa" />
      <NavLink text="Habilidades" to="/skills" />
      <NavLink text="Contacto" to="/contact" :highlight="true" />

    </nav>

    <!-- Mobile Button -->
    <button 
      @click="isOpen = !isOpen" 
      class="md:hidden flex flex-col justify-between w-6 h-5 cursor-pointer relative z-[60]"
    >
      <span 
        class="block w-full h-[2px] transition-all duration-300 origin-center"
        :class="isOpen ? 'rotate-45 translate-y-[9px] bg-white' : 'bg-[var(--color-yellow)]'"
      ></span>
      
      <span 
        class="block w-full h-[2px] transition-all duration-300"
        :class="isOpen ? 'opacity-0' : 'bg-[var(--color-yellow)]'"
      ></span>
      
      <span 
        class="block w-full h-[2px] transition-all duration-300 origin-center"
        :class="isOpen ? '-rotate-45 -translate-y-[9px] bg-white' : 'bg-[var(--color-yellow)]'"
      ></span>
    </button>

    <!-- Mobile Menu -->
    <div
      v-if="isOpen"
      class="absolute top-full left-0 w-full bg-[var(--color-bg)] flex flex-col items-center space-y-6 py-6 md:hidden shadow-xl border-b border-[var(--color-yellow)]/10 font-sans"
    >
      <NavLink text="Inicio" to="/" @click="isOpen = false" />
      <NavLink text="Sobre mí" to="/about" @click="isOpen = false" />
      <NavLink text="Proyectos" to="/projects" @click="isOpen = false" />
      <NavLink text="QA" to="/qa" @click="isOpen = false" />
      <NavLink text="Habilidades" to="/skills" @click="isOpen = false" />
      <NavLink text="Contacto" to="/contact" :highlight="true" @click="isOpen = false" />
    </div>

  </header>
</template>

<script setup>
import { ref } from 'vue'
import { RouterLink } from 'vue-router'
import NavLink from './NavLink.vue'
import logo from '../assets/Logo/logoAJ.png'

const isOpen = ref(false)
</script>
