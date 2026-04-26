<script setup lang="ts">
import { ref } from 'vue';
import axios from 'axios';

const nombrePokemon = ref('');
const pokemon = ref<any>(null);
const error = ref('');

const obtenerPokemon = async () => {
  pokemon.value = null;
  error.value = '';

  try {
    const response = await axios.get(
      `https://pokeapi.co/api/v2/pokemon/${nombrePokemon.value.toLowerCase().trim()}`
    );

    pokemon.value = response.data;
  } catch {
    error.value = 'Pokémon no encontrado.';
  }
};
</script>

<template>

  <h1>Buscador de Pokémon</h1>

  <input type="text" v-model="nombrePokemon" placeholder="Nombre del Pokémon" />

  <button @click="obtenerPokemon">
    Buscar
  </button>

  <p v-if="error">{{ error }}</p>

  <div v-if="pokemon">
    <h2>{{ pokemon.name }}</h2>

    <img :src="pokemon.sprites.other['official-artwork'].front_default" :alt="pokemon.name" />

    <br />

    <audio v-if="pokemon.cries?.latest" controls :src="pokemon.cries.latest"></audio>
  </div>

</template>

<style scoped></style>