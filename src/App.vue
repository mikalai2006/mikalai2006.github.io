<script setup lang="ts">
import HelloWorld from "./components/HelloWorld.vue";
import TheFooter from "./components/TheFooter.vue";
import TheHeader from "./components/TheHeader.vue";
</script>

<template>
  <div class="font-sans h-screen flex flex-col b-scroll">
    <TheHeader> </TheHeader>

    <div class="flex-auto flex items-center justify-center">
      <HelloWorld />
    </div>

    <TheFooter> </TheFooter>
  </div>
</template>
