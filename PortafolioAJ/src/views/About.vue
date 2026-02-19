<template>
  <section class="w-full min-h-screen px-6 md:px-20 py-24 bg-[var(--color-bg)] text-[var(--color-white)]">

    <!-- TÍTULO -->
    <div class="text-center mb-16">
      <h2 class="font-title text-4xl md:text-5xl text-[var(--color-yellow)] mb-4 animate-fadeIn">
        Sobre Mí
      </h2>
      <div class="w-24 h-1 bg-[var(--color-red)] mx-auto rounded-full animate-expand"></div>
    </div>

    <!-- CONTENIDO PRINCIPAL -->
    <div class="grid md:grid-cols-2 gap-12 items-center">

      <!-- LADO IZQUIERDO - HISTORIA -->
      <div class="space-y-6 animate-slideLeft">

        <h3 class="text-2xl font-semibold text-[var(--color-red)]">
          Ingeniero en Sistemas con enfoque en QA & Desarrollo
        </h3>

        <p class="text-gray-300 leading-relaxed">
          Soy Ingeniero en Sistemas egresado de la Universidad Mayor de San Simón.
          Me especializo en aseguramiento de la calidad de software (QA) y desarrollo web,
          combinando pensamiento analítico, atención al detalle y enfoque en buenas prácticas.
        </p>

        <p class="text-gray-400 leading-relaxed">
          He trabajado en diseño y ejecución de casos de prueba, documentación de bugs
          y automatización con herramientas como Appium. Mi experiencia en desarrollo
          frontend y backend me permite comprender el funcionamiento integral
          de las aplicaciones y detectar errores desde etapas tempranas.
        </p>

        <p class="text-gray-400 leading-relaxed">
          Actualmente continúo fortaleciendo mis habilidades en FlutterFlow,
          Supabase y análisis de datos con IA, manteniéndome en constante aprendizaje.
        </p>

      </div>

      <!-- LADO DERECHO - TARJETAS DINÁMICAS -->
      <div class="grid gap-6 animate-slideRight">

        <!-- EXPERIENCIA -->
        <div class="about-card">
          <h4 class="text-[var(--color-yellow)] font-semibold mb-2">Experiencia</h4>
          <p class="text-gray-300 text-sm">
            Pasante de Soporte TI en la Universidad Mayor de San Simón.
            Resolución de problemas técnicos, instalación de sistemas y optimización de procesos.
          </p>
        </div>

        <!-- QA -->
        <div class="about-card">
          <h4 class="text-[var(--color-yellow)] font-semibold mb-2">Control de Calidad</h4>
          <p class="text-gray-300 text-sm">
            Diseño de casos de prueba, ejecución manual y automatizada,
            documentación de errores y trabajo bajo metodología Scrum.
          </p>
        </div>

        <!-- DESARROLLO -->
        <div class="about-card">
          <h4 class="text-[var(--color-yellow)] font-semibold mb-2">Desarrollo</h4>
          <p class="text-gray-300 text-sm">
            Experiencia en Python, Java, JavaScript y PHP.
            Desarrollo frontend y backend con bases de datos relacionales.
          </p>
        </div>

        <!-- EDUCACIÓN -->
        <div class="about-card">
          <h4 class="text-[var(--color-yellow)] font-semibold mb-2">Educación</h4>
          <p class="text-gray-300 text-sm">
            Licenciatura en Ingeniería de Sistemas (2019 – 2024).
            Formación complementaria en QA, IA y Análisis de Datos.
          </p>
        </div>

      </div>

    </div>

  </section>
</template>

<script setup>
</script>

<style>

/* Animaciones */

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideLeft {
  from { opacity: 0; transform: translateX(-40px); }
  to { opacity: 1; transform: translateX(0); }
}

@keyframes slideRight {
  from { opacity: 0; transform: translateX(40px); }
  to { opacity: 1; transform: translateX(0); }
}

@keyframes expand {
  from { width: 0; }
  to { width: 6rem; }
}

.animate-fadeIn {
  animation: fadeIn 1s ease forwards;
}

.animate-slideLeft {
  animation: slideLeft 1s ease forwards;
}

.animate-slideRight {
  animation: slideRight 1s ease forwards;
}

.animate-expand {
  animation: expand 1s ease forwards;
}

/* Tarjetas dinámicas */
.about-card {
  background: rgba(255,255,255,0.03);
  padding: 1.5rem;
  border-radius: 1rem;
  border: 1px solid rgba(255,255,255,0.05);
  transition: all 0.3s ease;
}

.about-card:hover {
  transform: translateY(-5px);
  border-color: var(--color-red);
  box-shadow: 0 10px 25px rgba(225,6,0,0.2);
}

</style>
