<template>
  <section class="relative w-full min-h-screen flex flex-col md:flex-row items-center justify-center px-6 md:px-20
                   bg-gradient-to-b from-[#0B0B0B] via-[#111111] to-[#1A1A1A]">

    <!-- Foto dinámica -->
    <div class="w-full md:w-1/2 flex justify-center mb-10 md:mb-0 relative" ref="photoContainer">
      <img 
        src="../assets/fotoHome/4X4.jpeg" 
        alt="Angel Jherico Ascencio Pinto" 
        class="rounded-2xl w-64 md:w-80 shadow-xl transition-transform duration-500"
        :style="{ transform: `translateY(${photoOffset}px) scale(${hoverScale})` }"
        @mouseenter="hoverScale = 1.05"
        @mouseleave="hoverScale = 1"
      />
    </div>

    <!-- Información -->
    <div class="w-full md:w-1/2 text-center md:text-left">
      <!-- Nombre con fade-in -->
      <h1 class="text-4xl md:text-5xl font-title text-[var(--color-red)] font-bold mb-4 animate-fadeIn">
        Angel Jherico Ascencio Pinto
      </h1>

      <!-- Título profesional -->
      <p class="text-xl md:text-2xl text-[#E5E5E5] mb-6 animate-fadeIn delay-200">
        Probador de Control de Calidad Junior | Desarrollador Web & QA
      </p>

      <!-- Resumen -->
      <p class="text-gray-400 mb-6 max-w-md animate-fadeIn delay-400">
        Apasionado por QA y desarrollo web, creando soluciones eficientes y confiables. Experiencia en pruebas manuales y automatizadas, desarrollo frontend y backend, y análisis de datos.
      </p>

      <!-- CTA / Botones -->
      <div class="flex flex-wrap gap-4 justify-center md:justify-start animate-fadeIn delay-600">
        <RouterLink to="/projects" class="cta-btn bg-[var(--color-red)] hover:bg-[#FF4D4D] text-white">
          Ver Proyectos
        </RouterLink>
        <a 
          href="/Angel Jherico Ascencio Pinto CV español.pdf" 
          download="Angel Jherico Ascencio Pinto CV español.pdf"
          class="cta-btn border border-[var(--color-red)] hover:bg-[var(--color-red)] hover:text-white"
        >
          Descargar CV
        </a>
      </div>

      <!-- Datos rápidos -->
      <div class="flex flex-wrap gap-6 mt-8 text-gray-400 justify-center md:justify-start animate-fadeIn delay-800">
        <div class="flex items-center gap-2">📍 Cochabamba, Bolivia</div>
        <div class="flex items-center gap-2">📞 +591 79743664</div>
        <div class="flex items-center gap-2">✉️ angeljherico11@gmail.com</div>
      </div>

      <!-- Redes sociales -->
      <div class="flex gap-5 mt-6 justify-center md:justify-start">
        <a href="https://github.com/JHERICO-AJ" target="_blank">
          <img :src="github" alt="GitHub" class="h-6 w-6 hover:scale-110 transition duration-300" />
        </a>
        <a href="https://www.linkedin.com/in/angel-jherico-ascencio-pinto-2a197934b" target="_blank">
          <img :src="linkedin" alt="LinkedIn" class="h-6 w-6 hover:scale-110 transition duration-300" />
        </a>
        <a href="mailto:angeljherico11@gmail.com">
          <img :src="gmail" alt="Gmail" class="h-6 w-6 hover:scale-110 transition duration-300" />
        </a>
      </div>
    </div>

  </section>
</template>

<script setup>
import { RouterLink } from 'vue-router'
import { ref, onMounted, onUnmounted } from 'vue'

// Redes sociales
import github from '../assets/iconos/github.svg'
import linkedin from '../assets/iconos/linkedin.svg'
import gmail from '../assets/iconos/gmail.svg'

// Parallax foto
const photoOffset = ref(0)
const hoverScale = ref(1)
const photoContainer = ref(null)

const handleScroll = () => {
  if(photoContainer.value){
    const rect = photoContainer.value.getBoundingClientRect()
    photoOffset.value = rect.top * 0.05
  }
}

onMounted(() => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))
</script>

<style>
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fadeIn { animation: fadeIn 0.8s forwards; }
.animate-fadeIn.delay-200 { animation-delay: 0.2s; }
.animate-fadeIn.delay-400 { animation-delay: 0.4s; }
.animate-fadeIn.delay-600 { animation-delay: 0.6s; }
.animate-fadeIn.delay-800 { animation-delay: 0.8s; }

/* Botones CTA interactivos */
.cta-btn {
  padding: 0.7rem 1.5rem;
  border-radius: 0.5rem;
  font-weight: 600;
  transition: all 0.3s ease;
}
.cta-btn:hover {
  transform: scale(1.05);
}
</style>
