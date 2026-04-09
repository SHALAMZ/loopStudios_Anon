<script setup>
import { ref } from 'vue'
const isOpen = ref(false)
</script>

<template>
<div class="relative h-[600px]">

  <!-- Image -->
  <img 
    src="../assets/desktop/image-hero.jpg" 
    class="absolute inset-0 w-full h-full object-cover"
  />

  <!-- Overlay -->
  <div class="absolute inset-0 bg-black/40"></div>

  <!-- SECTION -->
  <section class="absolute top-0 w-full z-20">
    <div class="max-w-6xl mx-auto px-6 py-12">

      <!-- NAV -->
      <nav class="flex justify-between items-center text-white font-bold">

        <!-- logo -->
        <img src="../assets/logo.svg" alt="logo" />

        <!-- desktop menu -->
        <div class="hidden md:flex gap-8 text-sm font-sans">
          <div class="group">
            <a href="#">About</a>
            <div class="h-[2px] bg-white mt-1 scale-x-0 group-hover:scale-x-100 transition"></div>
          </div>
          <div class="group">
            <a href="#">Careers</a>
            <div class="h-[2px] bg-white mt-1 scale-x-0 group-hover:scale-x-100 transition"></div>
          </div>
          <div class="group">
            <a href="#">Events</a>
            <div class="h-[2px] bg-white mt-1 scale-x-0 group-hover:scale-x-100 transition"></div>
          </div>
          <div class="group">
            <a href="#">Products</a>
            <div class="h-[2px] bg-white mt-1 scale-x-0 group-hover:scale-x-100 transition"></div>
          </div>
          <div class="group">
            <a href="#">Support</a>
            <div class="h-[2px] bg-white mt-1 scale-x-0 group-hover:scale-x-100 transition"></div>
          </div>
        </div>

        <!-- hamburger -->
        <img 
          src="../assets/icon-hamburger.svg"
          class="md:hidden cursor-pointer"
          @click="isOpen = true"
        />

      </nav>

      <!-- HERO TEXT -->
      <div class="mt-24 mx-2">
        <div class="border border-white p-10 max-w-md">
          <h1 class="text-white text-5xl font-light tracking-wide">
            IMPRESSIVE <br />
            EXPERIENCES <br />
            THAT DELIVER
          </h1>
        </div>
      </div>

    </div>
  </section>

  <!-- 🔥 MOBILE MENU (แก้ตรงนี้) -->
  <div 
    v-if="isOpen"
    class="absolute top-0 right-0 h-full w-[70%] bg-black text-white z-50 flex flex-col p-6"
  >

    <!-- top -->
    <div class="flex justify-between items-center">
      <img src="../assets/logo.svg" class="w-32" />

      <img 
        src="../assets/icon-close.svg"
        class="cursor-pointer"
        @click="isOpen = false"
      />
    </div>

    <!-- menu -->
    <div class="flex flex-col mt-24 gap-8 text-2xl uppercase">
      <p>About</p>
      <p>Careers</p>
      <p>Events</p>
      <p>Products</p>
      <p>Support</p>
    </div>

  </div>

</div>
</template>

<style scoped></style>
