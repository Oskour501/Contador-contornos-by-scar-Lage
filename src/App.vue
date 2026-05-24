<script setup>
import { ref } from 'vue'

// O contador empeza en cero
const contador = ref(0)

// Función para incrementar cun límite máximo en 10
const incrementar = () => {
  if (contador.value < 10) {
    contador.value++
  }
}

// Función para decrementar cun límite mínimo en 0
const decrementar = () => {
  if (contador.value > 0) {
    contador.value--
  }
}
</script>

<template>
  <main style="text-align: center; margin-top: 50px; font-family: sans-serif;">
    <h1>Proxecto VUE: Contador</h1>
    
    <div style="font-size: 4rem; margin: 20px; font-weight: bold; color: #42b883;">
      {{ contador }}
    </div>

    <button @click="decrementar" style="font-size: 1.5rem; margin: 5px; padding: 10px 20px; cursor: pointer;">- Decrementar</button>
    <button @click="incrementar" style="font-size: 1.5rem; margin: 5px; padding: 10px 20px; cursor: pointer;">+ Incrementar</button>

    <div style="margin-top: 20px; height: 30px;">
      <p v-if="contador === 10" style="color: red; font-weight: bold;">Límite máximo acadado (10)</p>
      <p v-if="contador === 0" style="color: #35495e; font-weight: bold;">Límite mínimo acadado (0)</p>
    </div>
  </main>
</template>