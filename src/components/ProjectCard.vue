<script setup>
import StatusBadge from "./StatusBadge.vue";

defineProps(["title", "description"]);
</script>

<template>
  <div class="bg-emerald-50 p-3">
    <img src="" alt="" />
    <h2 class="text-xl">{{ title }}</h2>
    <p class="text-sm">
      {{ description }}
    </p>
    <StatusBadge label="vue.js"></StatusBadge>
  </div>
</template>
