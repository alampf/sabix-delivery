<script setup lang="ts"></script>
<template>
  <section id="download" class="flex items-center justify-center py-20 px-6">
    <div class="w-full max-w-6xl rounded-3xl bg-linear-to-r from-[#7e097e] via-[#9d2a9c] to-[#bc4ab9] shadow-2xl">
      <div class="flex flex-col-reverse lg:flex-row items-center justify-between gap-12 p-10 md:p-16">
        <!-- Información -->
        <div class="text-white max-w-xl">
          <h1 class="text-4xl md:text-5xl font-bold leading-tight">
            Descarga la app de
            <span class="text-[#fa8bf5]">Sabix Delivery</span>
          </h1>

          <p class="mt-6 text-lg text-purple-100">
            Pide comida de tus restaurantes favoritos, sigue tu pedido en tiempo
            real y disfruta de promociones exclusivas desde nuestra aplicación.
          </p>

          <!-- Botón de descarga -->
          <div class="mt-8">
            <a href="https://github.com/alampf/sabix-delivery-apk/releases/download/v1.0/sabix_delivery_cliente.apk"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-3 bg-white hover:bg-[#f770f1] text-purple-950 font-bold text-lg px-8 py-4 rounded-full shadow-lg transition duration-300 hover:scale-105">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24"
                stroke="currentColor" stroke-width="2.5">
                <path stroke-linecap="round" stroke-linejoin="round"
                  d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
              </svg>
              Descargar app
            </a>
          </div>
        </div>

        <!-- Mockup del teléfono -->
        <div class="flex justify-center">
          <img src="../assets/screen_one.jpg" alt="Sabix Delivery"
            class="w-72 lg:w-80 drop-shadow-2xl animate-float rounded-xl" />
        </div>
      </div>
    </div>
  </section>
</template>