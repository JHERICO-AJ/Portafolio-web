<script setup>
import { ref } from "vue"

const qaSkills = ref([
  { name: "Pruebas Funcionales", level: 90 },
  { name: "Testing Manual", level: 95 },
  { name: "Automatización (Appium)", level: 70 },
  { name: "Reporte de Bugs", level: 90 },
  { name: "Trabajo en Scrum", level: 85 },
])
</script>

<template>
  <div
    class="bg-[#111] p-8 rounded-2xl border border-gray-800
           hover:border-[var(--color-red)]
           transition-all duration-500"
  >
    <h3
      class="text-2xl mb-8 font-semibold"
      style="color: var(--color-red);"
    >
      📊 Competencias Técnicas
    </h3>

    <div class="space-y-6">
      <div v-for="(skill, index) in qaSkills" :key="index">

        <div class="flex justify-between text-sm mb-2">
          <span>{{ skill.name }}</span>
          <span style="color: var(--color-yellow);">
            {{ skill.level }}%
          </span>
        </div>

        <div class="w-full bg-gray-800 h-2 rounded-full overflow-hidden">
          <div
            class="h-2 rounded-full transition-all duration-1000"
            :style="{
              width: skill.level + '%',
              backgroundColor: 'var(--color-red)'
            }"
          ></div>
        </div>

      </div>
    </div>
  </div>
</template>
