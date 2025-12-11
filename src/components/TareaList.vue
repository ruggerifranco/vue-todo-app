<template>
  <ul style="margin: 12px 0">
    <transition-group name="fade" tag="ul">
      <li
        v-for="(t, i) in tareas"
        :key="t.texto + i"
        :class="{ completada: t.completada }"
      >
        {{ t.texto }}

        <button @click="completarTarea(i)">✔️</button>
        <button @click="borrarTarea(i)">❌</button>
      </li>
    </transition-group>
  </ul>
</template>

<script setup>
defineProps({
  tareas: Array,
});

const emit = defineEmits(["completar", "borrar"]);

function completarTarea(index) {
  emit("completar", index);
}

function borrarTarea(index) {
  emit("borrar", index);
}
</script>

<style scoped>
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

.fade-enter-to,
.fade-leave-from {
  opacity: 1;
  transform: translateY(0);
}

.fade-enter-active,
.fade-leave-active {
  transition: all 0.3s ease;
}

li {
  transition: opacity 0.3s, transform 0.3s;
}

li.completada {
  transform: scale(0.97);
  opacity: 0.6;
}
</style>
