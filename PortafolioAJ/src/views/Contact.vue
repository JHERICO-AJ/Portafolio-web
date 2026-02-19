<script setup>
import { ref } from "vue"

// Enlaces
const contactLinks = ref([
  {
    name: "Email",
    url: "mailto:angeljherico11@gmail.com",
    icon: "✉️",
  },
  {
    name: "LinkedIn",
    url: "https://www.linkedin.com/in/angel-jherico-ascencio-pinto-2a197934b",
    icon: "💼",
  },
  {
    name: "GitHub",
    url: "https://github.com/JHERICO-AJ",
    icon: "💻",
  },
])
</script>

<template>
  <section id="contacto" class="min-h-screen px-6 py-24 flex flex-col items-center bg-[var(--color-bg)] text-[var(--color-white)]">
    
    <!-- Título -->
    <h2 class="text-4xl font-title text-[var(--color-red)] mb-8 animate-fadeIn">
      📬 Contacto
    </h2>

    <!-- Mensaje -->
    <p class="text-center max-w-xl mb-12 text-lg animate-fadeIn delay-200">
      Estoy abierto a oportunidades como <strong>QA / Desarrollador Junior / Soporte IT</strong>.<br>
      Si deseas colaborar o tienes una propuesta, contáctame.
    </p>

    <!-- Enlaces / Botones -->
    <div class="flex flex-wrap gap-6 mb-12 animate-fadeIn delay-400 justify-center">
      <a
        v-for="(link, i) in contactLinks"
        :key="i"
        :href="link.url"
        target="_blank"
        class="flex items-center gap-2 px-5 py-3 border border-[var(--color-red)] rounded-xl hover:bg-[var(--color-red)] hover:text-[var(--color-white)] transition-all duration-300 font-semibold shadow-md"
      >
        <span class="text-xl">{{ link.icon }}</span>
        <span>{{ link.name }}</span>
      </a>

      <!-- Botón Descargar CV -->
      <a
        href="/Angel Jherico Ascencio Pinto CV español.pdf"
        target="_blank"
        download
        class="flex items-center gap-2 px-5 py-3 border border-[var(--color-red)] rounded-xl hover:bg-[var(--color-red)] hover:text-[var(--color-white)] transition-all duration-300 font-semibold shadow-md"
      >
        📄 Descargar CV
      </a>
    </div>

    <!-- Formulario -->
    <form class="w-full max-w-xl flex flex-col gap-6 animate-fadeIn delay-600">
      <input
        type="text"
        placeholder="Nombre"
        class="p-4 rounded-lg border border-gray-700 bg-[var(--color-bg)] text-[var(--color-white)] placeholder-gray-500 focus:border-[var(--color-red)] focus:ring-[var(--color-red)] focus:outline-none transition-all duration-300"
      />
      <input
        type="email"
        placeholder="Email"
        class="p-4 rounded-lg border border-gray-700 bg-[var(--color-bg)] text-[var(--color-white)] placeholder-gray-500 focus:border-[var(--color-red)] focus:ring-[var(--color-red)] focus:outline-none transition-all duration-300"
      />
      <textarea
        placeholder="Mensaje"
        rows="5"
        class="p-4 rounded-lg border border-gray-700 bg-[var(--color-bg)] text-[var(--color-white)] placeholder-gray-500 focus:border-[var(--color-red)] focus:ring-[var(--color-red)] focus:outline-none transition-all duration-300 resize-none"
      ></textarea>
      <button
        type="submit"
        class="self-start px-6 py-3 bg-[var(--color-red)] hover:bg-[#FF3B3B] rounded-xl font-title text-white shadow-lg transition-all duration-300"
      >
        Enviar
      </button>
    </form>

  </section>
</template>

<style>
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fadeIn { animation: fadeIn 0.8s forwards; }
.animate-fadeIn.delay-200 { animation-delay: 0.2s; }
.animate-fadeIn.delay-400 { animation-delay: 0.4s; }
.animate-fadeIn.delay-600 { animation-delay: 0.6s; }
</style>
