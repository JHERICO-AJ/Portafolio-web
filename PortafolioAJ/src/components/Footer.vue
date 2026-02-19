<template>
  <footer class="relative text-[var(--color-white)] pt-16 pb-12 px-6 md:px-12 overflow-hidden
                 bg-gradient-to-t from-[#050505] via-[#0B0B0B] to-[#111111]
                 border-t border-[var(--color-red)]/20">

    <!-- Línea roja superior -->
    <div class="absolute top-0 left-0 w-full h-[2px] 
                bg-gradient-to-r from-transparent via-[var(--color-red)] to-transparent 
                opacity-30">
    </div>

    <div class="relative max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-4 gap-14">

      <!-- Logo + Nombre -->
      <div class="flex flex-col gap-4">
        <RouterLink to="/" class="flex items-center gap-3 group">
          <img :src="logo" alt="Angel Jherico Logo" class="h-12 w-auto object-contain" />
          <span class="text-2xl font-title text-[var(--color-red)]
                       group-hover:text-[#FF4D4D] transition duration-500">
            Angel Jherico
          </span>
        </RouterLink>
        <p class="text-sm text-[#BFBFBF] leading-relaxed">
          Bienvenido a mi portafolio. Aquí comparto mis proyectos, habilidades y experiencia
          en desarrollo web y QA, mostrando mi pasión por la tecnología y la calidad en el software.
        </p>
      </div>

      <!-- Contacto -->
      <div>
        <h3 class="font-title text-xl text-[var(--color-red)] mb-4">
          Contacto
        </h3>
        <ul class="space-y-3 text-sm text-[#BFBFBF]">
          <li>
            <a href="mailto:angeljherico11@gmail.com" class="hover:text-[#FF4D4D] transition duration-300">
              ✉️ angeljherico11@gmail.com
            </a>
          </li>
          <li>
            <a href="tel:+59179743664" class="hover:text-[#FF4D4D] transition duration-300">
              📞 +591 79743664
            </a>
          </li>
          <li>
            <a href="https://www.linkedin.com/in/angel-jherico-ascencio-pinto-2a197934b" target="_blank" class="hover:text-[#FF4D4D] transition duration-300">
              🔗 LinkedIn
            </a>
          </li>
          <li>
            <a href="https://www.google.com/maps?q=Cochabamba,+Bolivia" target="_blank" class="hover:text-[#FF4D4D] transition duration-300">
              📍 Cochabamba, Bolivia
            </a>
          </li>
        </ul>
      </div>

      <!-- Navegación -->
      <div>
        <h3 class="font-title text-xl text-[var(--color-red)] mb-4">
          Explora
        </h3>
        <ul class="space-y-3 text-sm text-[#BFBFBF]">
          <li>
            <RouterLink to="/projects" class="hover:text-[#FF4D4D] transition duration-300">
              💻 Proyectos
            </RouterLink>
          </li>
          <li>
            <RouterLink to="/qa" class="hover:text-[#FF4D4D] transition duration-300">
              ✅ QA / Pruebas
            </RouterLink>
          </li>
          <li>
            <RouterLink to="/skills" class="hover:text-[#FF4D4D] transition duration-300">
              🛠 Habilidades
            </RouterLink>
          </li>
        </ul>
      </div>

      <!-- Redes sociales -->
      <div class="flex flex-col justify-between">
        <h3 class="font-title text-xl text-[var(--color-red)] mb-4">
          Sígueme
        </h3>
        <div class="flex gap-5 items-center">
          <a href="https://www.facebook.com/angeljherico" target="_blank"
             class="group transition duration-300 hover:scale-110">
            <img :src="facebook" alt="Facebook" class="h-6 w-6 group-hover:drop-shadow-[0_0_8px_#FF4D4D]" />
          </a>
          <a href="https://www.instagram.com/angeljherico" target="_blank"
             class="group transition duration-300 hover:scale-110">
            <img :src="instagram" alt="Instagram" class="h-6 w-6 group-hover:drop-shadow-[0_0_8px_#FF4D4D]" />
          </a>
          <a href="https://wa.me/59179743664" target="_blank"
             class="group transition duration-300 hover:scale-110">
            <img :src="whatsapp" alt="WhatsApp" class="h-6 w-6 group-hover:drop-shadow-[0_0_8px_#FF4D4D]" />
          </a>
          <a href="https://www.linkedin.com/in/angel-jherico-ascencio-pinto-2a197934b" target="_blank"
             class="group transition duration-300 hover:scale-110">
            <img :src="linkedin" alt="LinkedIn" class="h-6 w-6 group-hover:drop-shadow-[0_0_8px_#FF4D4D]" />
          </a>
          <a href="mailto:angeljherico11@gmail.com" class="group transition duration-300 hover:scale-110">
            <img :src="gmail" alt="Gmail" class="h-6 w-6 group-hover:drop-shadow-[0_0_8px_#FF4D4D]" />
          </a>
          <a href="https://github.com/JHERICO-AJ" target="_blank" class="group transition duration-300 hover:scale-110">
            <img :src="github" alt="GitHub" class="h-6 w-6 group-hover:drop-shadow-[0_0_8px_#FF4D4D]" />
          </a>
        </div>

        <!-- Línea inferior -->
        <div class="mt-12 h-[1px] w-full 
                    bg-gradient-to-r from-transparent via-[var(--color-red)] to-transparent 
                    opacity-30">
        </div>

        <div class="text-xs text-[#777777] mt-4">
          © {{ year }} Angel Jherico. Todos los derechos reservados.
        </div>
      </div>

    </div>
  </footer>
</template>

<script setup>
import { RouterLink } from 'vue-router'
import logo from '../assets/logo/logoAJ.png'

// Redes sociales
import facebook from '../assets/iconos/facebook.svg'
import instagram from '../assets/iconos/instagram.svg'
import whatsapp from '../assets/iconos/whatsapp.svg'
import linkedin from '../assets/iconos/linkedin.svg'
import gmail from '../assets/iconos/gmail.svg'
import github from '../assets/iconos/github.svg'

const year = new Date().getFullYear()
</script>
