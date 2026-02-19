<script setup>
import { ref } from "vue"

const activeIndex = ref(null)

const skills = [
  {
    title: "Lenguajes",
    items: ["Python", "Java", "JavaScript", "PHP"],
  },
  {
    title: "Bases de datos",
    items: ["MySQL", "HeidiSQL", "SQL Server"],
  },
  {
    title: "Tecnologías Web",
    items: ["HTML", "CSS", "PHP básico", "React"],
  },
  {
    title: "Herramientas de prueba y QA",
    items: [
      "QASE (casos de prueba, ejecución, bugs)",
      "Appium",
    ],
  },
  {
    title: "Gestión ágil y proyectos",
    items: ["Scrum", "Trello", "Taiga", "JIRA"],
  },
  {
    title: "Datos y visualización",
    items: ["Power BI"],
  },
  {
    title: "Otras habilidades",
    items: [
      "Git",
      "Microsoft Project",
      "Microsoft Visio",
      "UI/UX básico (Balsamiq, Figma)",
      "Redes",
      "Soporte técnico",
    ],
  },
  {
    title: "Actualmente aprendiendo",
    items: ["FlutterFlow", "Supabase"],
  },
]

const toggle = (index) => {
  activeIndex.value = activeIndex.value === index ? null : index
}
</script>

<template>
  <section class="min-h-screen px-6 py-24 relative overflow-hidden">

    <!-- Fondo Neon -->
    <div class="absolute inset-0 opacity-10 pointer-events-none">
      <div
        class="absolute top-0 left-1/2 w-[700px] h-[700px] blur-[160px]"
        style="background: var(--color-red); transform: translateX(-50%);"
      ></div>
    </div>

    <div class="max-w-5xl mx-auto relative z-10">

      <!-- Título -->
      <h2
        class="text-4xl md:text-5xl text-center mb-20 font-title"
        style="color: var(--color-yellow);"
      >
        🚀 HABILIDADES TÉCNICAS
      </h2>

      <!-- Acordeón -->
      <div class="space-y-6">

        <div
          v-for="(category, index) in skills"
          :key="index"
          class="bg-[#111] border border-gray-800
                 rounded-2xl overflow-hidden
                 transition-all duration-500
                 hover:border-[var(--color-red)]"
        >

          <!-- Header -->
          <button
            @click="toggle(index)"
            class="w-full text-left px-8 py-6 flex justify-between items-center"
          >
            <span
              class="text-lg font-semibold tracking-wide"
              style="color: var(--color-red);"
            >
              {{ category.title }}
            </span>

            <span
              class="transition-transform duration-300"
              :class="{ 'rotate-180': activeIndex === index }"
              style="color: var(--color-yellow);"
            >
              ▼
            </span>
          </button>

          <!-- Contenido -->
          <div
            class="transition-all duration-500 px-8"
            :class="activeIndex === index
              ? 'max-h-96 py-6 opacity-100'
              : 'max-h-0 opacity-0 overflow-hidden'"
          >

            <div class="flex flex-wrap gap-3">

              <span
                v-for="(item, i) in category.items"
                :key="i"
                class="px-4 py-2 text-sm rounded-full
                       border border-gray-700
                       transition-all duration-300
                       hover:bg-[var(--color-red)]
                       hover:text-white
                       hover:shadow-[0_0_10px_var(--color-red)]"
              >
                {{ item }}
              </span>

            </div>

          </div>

        </div>

      </div>

    </div>
  </section>
</template>
