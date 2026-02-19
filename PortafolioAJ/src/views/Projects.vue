<script setup>
import { ref } from "vue"

const projects = ref([
  {
    title: "Sistema de Reconocimiento de Lengua de Señas",
    tech: ["Python", "Procesamiento de Imágenes"],
    description:
      "Desarrollo de un sistema de reconocimiento de gestos mediante visión computacional para interpretar señas en tiempo real.",
    icon: "🖐️",
  },
  {
    title: "Sistema de Gestión de Censos",
    tech: ["Java", "HeidiSQL", "SQL"],
    description:
      "Sistema completo para registro y consulta de datos censales con persistencia en base de datos relacional.",
    icon: "📊",
  },
  {
    title: "Pruebas Automatizadas de Aplicaciones Móviles",
    tech: ["Appium", "QA Automation"],
    description:
      "Diseño y ejecución de scripts automatizados para pruebas funcionales en aplicaciones móviles.",
    icon: "📱",
  },
  {
    title: "Web Scraping y Análisis de Datos",
    tech: ["Python", "Power BI", "Hadoop", "MapReduce"],
    description:
      "Extracción, transformación y análisis de grandes volúmenes de datos con dashboards interactivos.",
    icon: "📈",
  },
  {
    title: "Simulación de Plataforma de Hosting",
    tech: ["Redes", "Hosting", "Infraestructura"],
    description:
      "Implementación de un servicio básico de hosting para almacenamiento y publicación de páginas web.",
    icon: "🌐",
  },
  {
    title: "Sistemas de Simulación Académicos",
    tech: ["Java", "Modelado Lógico"],
    description:
      "Desarrollo de simulaciones académicas aplicando programación orientada a objetos y modelado lógico.",
    icon: "⚙️",
  },
])
</script>

<template>
  <section id="proyectos" class="min-h-screen bg-gray-950 text-white px-6 py-20">
    <div class="max-w-6xl mx-auto">
      
      <!-- Título -->
      <h2 
        class="text-4xl font-bold text-center mb-16 font-title"
        style="color: var(--color-yellow);"
      >
        🚀 Proyectos Destacados
      </h2>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div
          v-for="(project, index) in projects"
          :key="index"
          class="bg-gray-900 rounded-2xl p-6 shadow-lg 
                 hover:scale-105 hover:bg-gray-800 
                 transition-all duration-300 
                 border border-gray-800"
          @mouseover="$event.currentTarget.style.borderColor='var(--color-red)'"
          @mouseleave="$event.currentTarget.style.borderColor='#1f2937'"
        >
          <!-- Icono -->
          <div 
            class="text-4xl mb-4"
            style="color: var(--color-red);"
          >
            {{ project.icon }}
          </div>

          <!-- Título proyecto -->
          <h3 
            class="text-xl font-semibold mb-3"
            style="color: var(--color-red);"
          >
            {{ project.title }}
          </h3>

          <!-- Descripción -->
          <p class="text-gray-400 text-sm mb-4">
            {{ project.description }}
          </p>

          <!-- Tecnologías -->
          <div class="flex flex-wrap gap-2">
            <span
              v-for="(tech, i) in project.tech"
              :key="i"
              class="px-3 py-1 rounded-full text-xs"
              style="
                background-color: rgba(225, 6, 0, 0.1);
                color: var(--color-red);
              "
            >
              {{ tech }}
            </span>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>
