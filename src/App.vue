<script setup>
import Buttons from './components/Buttons.vue';
import Badges from './components/Badges.vue';
import Alerts from './components/Alerts.vue';
import FormControls from './components/FormControls.vue';
import Cards from './components/Cards.vue';
import Responsives from './components/Responsives.vue';
</script>

<template>
  <div class="w-screen bg-white">
    <div class=" px-12 py-4 lg:px-64 md:px-24 lg:py-8 w-/5 space-y-2">
      <p class=" text-blue-500 text-sm font-medium">TAILWIND CSS + VUE.JS</p>
      <h1 class=" font-bold text-4xl">UI Kit Page Listing</h1>
      <p class="text-sm text-gray-600">This page demonstrates reusable UI patterns including buttons, badges, alerts, form controls, cards, and responsive layout sections.</p>
    </div>

    <div class="w-full bg-gray-100 px-12 md:px-24 lg:px-64 space-y-4 py-4">
      <Buttons/>
      <Badges/>
      <Alerts/>
      <FormControls/>
      <Cards/>
      <Responsives/>
    </div>
  </div>
</template>
