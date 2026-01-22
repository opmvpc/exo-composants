<script setup>
import ProjectCard from "./components/ProjectCard.vue";
import StatusBadge from "./components/StatusBadge.vue";
</script>

<template>
  <div class="bg-emerald-200 min-h-screen">
    <h1 class="text-2xl">Coucou</h1>

    <div class="space-x-4 py-10">
      <StatusBadge label="Publié" variant="success" />
      <StatusBadge label="En attente" variant="warning" />
      <StatusBadge label="Rejeté" variant="error" />
      <StatusBadge label="Nouveau" />
    </div>

    <div class="grid grid-cols-3 gap-4">
      <ProjectCard
        title="Café Bohème"
        description="Site vitrine pour un restaurant branché de Bruxelles"
      />
      <ProjectCard
        title="Portfolio Designer"
        description="Site vitrine pour un restaurant branché de Bruxelles"
      />
      <ProjectCard
        title="App Fitness"
        description="Site vitrine pour un restaurant branché de Bruxelles"
      />
    </div>
  </div>
</template>

<style scoped></style>
