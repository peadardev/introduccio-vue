<template>
  <main style="padding: 1rem">
    <h1>hello world</h1>
    <p>hello world from template</p>

    <PrimerComponenteSFC />
    <hr />
    <ExempleReactivitat />
    <hr />
    <EjemploEventoClick />
    <hr />
    <EjemploLista />
    <hr />
    <EjemploVisibilidad />
    <hr />
    <EjemploVariableComputada />
  </main>
</template>

<script setup lang="ts">
import PrimerComponenteSFC from './components/PrimerComponenteSFC.vue';
import ExempleReactivitat from './components/ExempleReactivitat.vue';
import EjemploEventoClick from './components/EjemploEventoClick.vue';
import EjemploLista from './components/EjemploLista.vue';
import EjemploVisibilidad from './components/EjemploVisibilidad.vue';
import EjemploVariableComputada from './components/EjemploVariableComputada.vue';
console.log('hello world console.log');
</script>

<style>
body {
  font-family: Arial, sans-serif;
}
</style>
