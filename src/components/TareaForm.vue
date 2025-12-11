<template>
  <input
    type="text"
    v-model="nuevaTarea"
    placeholder="Nueva tarea"
    style="margin-right: 6px"
  />

  <button @click="enviarTarea">Agregar Tarea</button>
</template>

<script setup>
import { ref } from "vue";

const nuevaTarea = ref("");
const emit = defineEmits(["agregar"]);

function enviarTarea() {
  if (nuevaTarea.value.trim() === "") return;

  emit("agregar", nuevaTarea.value);
  nuevaTarea.value = "";
}
</script>

<style scoped></style>
