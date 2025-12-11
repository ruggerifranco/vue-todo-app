<template>
  <TareaForm @agregar="agregarTarea" />

  <div style="margin: 12px 0">
    <button @click="filtro = 'todas'">Todas</button>
    <button @click="filtro = 'completadas'">Completadas</button>
    <button @click="filtro = 'pendientes'">Pendientes</button>
  </div>

  <TareaList :tareas="tareasFiltradas" @completar="marcarTarea" @borrar="borrarTarea" />
</template>

<script setup>
import TareaForm from "./components/TareaForm.vue";
import TareaList from "./components/TareaList.vue";

import { ref, watch, computed } from "vue";

const tareas = ref([]);
const guardadas = localStorage.getItem("tareas");
const filtro = ref("todas");

if (guardadas) {
  tareas.value = JSON.parse(guardadas);
}

watch(
  tareas,
  (nuevasTareas) => {
    localStorage.setItem("tareas", JSON.stringify(nuevasTareas));
  },
  { deep: true }
);

function agregarTarea(nuevaTarea) {
  tareas.value.push({
    texto: nuevaTarea,
    completada: false,
  });
}

function borrarTarea(index) {
  tareas.value.splice(index, 1);
}

function marcarTarea(index) {
  // protegerse por si index es inválido
  if (index < 0 || index >= tareas.value.length) return;
  tareas.value[index].completada = !tareas.value[index].completada;
}

const tareasFiltradas = computed(() => {
  if (filtro.value === "completadas") {
    return tareas.value.filter((tarea) => tarea.completada);
  }
  if (filtro.value === "pendientes") {
    return tareas.value.filter((tarea) => !tarea.completada);
  }
  return tareas.value;
});
</script>

<style scoped>
/* opcional: estilos simples para los botones */
button {
  margin-right: 6px;
  padding: 6px 10px;
  cursor: pointer;
}
</style>
