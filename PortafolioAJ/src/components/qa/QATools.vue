<script setup>
const tools = [
  {
    name: "QASE",
    description: "Gestión profesional de casos de prueba.",
    icon: new URL("../../assets/iconosQA/qase.svg", import.meta.url).href,
  },
  {
    name: "Appium",
    description: "Automatización de pruebas móviles.",
    icon: new URL("../../assets/iconosQA/appium.svg", import.meta.url).href,
  },
  {
    name: "JIRA",
    description: "Gestión y seguimiento de incidencias.",
    icon: new URL("../../assets/iconosQA/jira.svg", import.meta.url).href,
  },
  {
    name: "Trello",
    description: "Organización visual de tareas.",
    icon: new URL("../../assets/iconosQA/trello.svg", import.meta.url).href,
  },
  {
    name: "Taiga",
    description: "Metodologías ágiles y Scrum.",
    icon: new URL("../../assets/iconosQA/taiga.svg", import.meta.url).href,
  },
  {
    name: "Git",
    description: "Control de versiones y colaboración.",
    icon: new URL("../../assets/iconosQA/github.svg", import.meta.url).href,
  },
]
</script>

<template>
  <div class="text-center">

    <h3
      class="text-2xl mb-12 font-semibold"
      style="color: var(--color-yellow);"
    >
      🛠 Herramientas QA
    </h3>

    <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-6 gap-10">

      <div
        v-for="(tool, index) in tools"
        :key="index"
        class="group relative bg-[#111]
               p-6 rounded-2xl
               border border-gray-800
               transition-all duration-500
               hover:-translate-y-3
               hover:border-[var(--color-red)]"
      >

        <!-- Glow -->
        <div
          class="absolute inset-0 rounded-2xl opacity-0
                 group-hover:opacity-100
                 transition-all duration-500 blur-xl"
          style="background: var(--color-red);"
        ></div>

        <div class="relative z-10 flex flex-col items-center">

          <img
            :src="tool.icon"
            :alt="tool.name"
            class="w-12 h-12 mb-4 transition-all duration-500
                   group-hover:scale-125"
          />

          <span class="text-sm font-medium">
            {{ tool.name }}
          </span>

        </div>

        <!-- Tooltip -->
        <div
          class="absolute bottom-full mb-4 left-1/2 -translate-x-1/2
                 bg-black text-xs px-3 py-2 rounded-lg
                 opacity-0 group-hover:opacity-100
                 transition-all duration-300
                 border border-[var(--color-red)]
                 whitespace-nowrap"
          style="color: var(--color-yellow);"
        >
          {{ tool.description }}
        </div>

      </div>

    </div>
  </div>
</template>

<style scoped>
.group:hover img {
  filter: drop-shadow(0 0 8px var(--color-red));
}
</style>
