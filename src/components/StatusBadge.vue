<script setup>
import { computed } from "vue";

const props = defineProps({
  label: {
    type: String,
    required: true,
  },
  variant: {
    type: String,
    default: "info",
    validator: (v) => ["success", "warning", "error", "info"].includes(v),
  },
});

const classes = computed(() => {
  const variants = {
    success: "bg-green-100 text-green-800",
    warning: "bg-yellow-100 text-yellow-800",
    error: "bg-red-100 text-red-800",
    info: "bg-blue-100 text-blue-800",
  };
  return variants[props.variant];
});
</script>

<template>
  <span :class="classes" class="rounded-full px-3 py-1 text-sm font-medium">{{ label }}</span>
</template>
