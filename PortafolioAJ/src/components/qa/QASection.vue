<script setup>
import QAProfile from "./QAProfile.vue"
import QASkills from "./QASkills.vue"
import QATools from "./QATools.vue"
</script>

<template>
  <section id="qa" class="min-h-screen px-6 py-24 relative overflow-hidden">

    <!-- Fondo Neon -->
    <div class="absolute inset-0 opacity-10 pointer-events-none">
      <div
        class="absolute top-0 left-1/2 w-[600px] h-[600px] blur-[150px]"
        style="background: var(--color-red); transform: translateX(-50%);"
      ></div>
    </div>

    <div class="max-w-6xl mx-auto relative z-10">

      <h2
        class="text-4xl md:text-5xl text-center mb-20 font-title"
        style="color: var(--color-yellow);"
      >
        🧪 CONTROL DE CALIDAD (QA)
      </h2>

      <div class="grid md:grid-cols-2 gap-16 mb-24">
        <QAProfile />
        <QASkills />
      </div>

      <QATools />

    </div>
  </section>
</template>
