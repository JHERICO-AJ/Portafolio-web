<template>
  <RouterLink 
    :to="to" 
    class="relative inline-block overflow-hidden group transition-all duration-300 font-sans"
    :class="highlight 
      ? 'px-5 py-2 border border-[var(--color-yellow)] text-[var(--color-yellow)] hover:bg-[var(--color-yellow)] hover:text-black'
      : 'text-white'"
  >
    <span class="relative flex justify-center overflow-hidden">
      
      <!-- Texto normal -->
      <span class="flex justify-center">
        <span
          v-for="(char, i) in text.split('')"
          :key="'normal-' + i"
          class="inline-block transform transition-transform duration-300 group-hover:-translate-y-full"
          :style="{ transitionDelay: i * 35 + 'ms' }"
          :class="!highlight ? 'group-hover:text-[var(--color-red)]' : ''"
        >
          {{ char === ' ' ? '\u00A0' : char }}
        </span>
      </span>

      <!-- Texto hover -->
      <span class="absolute left-0 top-0 flex justify-center w-full">
        <span
          v-for="(char, i) in text.split('')"
          :key="'hover-' + i"
          class="inline-block transform translate-y-full transition-transform duration-300 group-hover:translate-y-0"
          :style="{ transitionDelay: i * 35 + 'ms' }"
          :class="!highlight ? 'text-[var(--color-red)]' : ''"
        >
          {{ char === ' ' ? '\u00A0' : char }}
        </span>
      </span>

    </span>
  </RouterLink>
</template>

<script setup>
import { RouterLink } from 'vue-router'

defineProps({
  text: { type: String, required: true },
  to: { type: String, required: true },
  highlight: { type: Boolean, default: false }
})
</script>
