<template>
  <div class="container">
    <div class="hero">
      <h1>Recepti</h1>
      <p>Ovdje ćete pronaći mnoštvo recepata za svaki okus i prigodu.</p>
      <input type="text" v-model="searchQuery" placeholder="Pretraži recepte..." class="search-bar" />
    </div>

    <div class="image-grid">
      <div v-for="(recipe, index) in filteredRecipes" :key="index" class="image-container">
        <router-link :to="`/recept/${recipe.index + 1}`">
          <img :src="recipe.image" alt="Recept Image" class="recipe-image" />
        </router-link>
        <div class="image-overlay">
          <p class="image-text">{{ recipe.text }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import burek from '@/images/Burek-pita.jpg';
import cevapi from '@/images/CevabzinicaKorzo2.jpg';
import chickenburger from '@/images/chickenburger.jpg';
import kebab from '@/images/kebab.jpeg';
import kombinacija from '@/images/kombinacija.jpg';
import sudzukice from '@/images/sudzukice.jpg';
import mijesano from '@/images/mijesano.jpg';

const recipes = [
  { image: burek, text: "Pita sa sjeckanom teletinom ispod peke", index: 0 },
  { image: cevapi, text: "Tradicionalni ćevapi", index: 1 },
  { image: chickenburger, text: "Burger od paniranog pilećeg filea", index: 2 },
  { image: kebab, text: "Meso od junetine,teletine ili piletine u lepinji.", index: 3 },
  { image: kombinacija, text: "Kombinacija 2 tradicionalna jela(ćevapi + pljeskavica ili sudžukice ili teleća šnicla)", index: 4 },
  { image: sudzukice, text: "Mini tradicionalne kobasice", index: 5 },
  { image: mijesano, text: "Miješano meso tradicionalno,svih vrsta", index: 6 },
];

const searchQuery = ref('');

const filteredRecipes = computed(() => {
  return recipes.filter(recipe =>
    recipe.text.toLowerCase().includes(searchQuery.value.toLowerCase())
  );
});
</script>

<style scoped>
.container {
  width: 90%;
  margin: 0 auto;
  padding: 40px;
  background-color: #ffffff;
  border-radius: 16px;
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.1);
  font-family: 'Poppins', sans-serif;
  color: #333;
  text-align: center;
  margin-top: 80px;
}
.hero h1 {
  font-size: 48px;
  font-weight: 700;
  color: #ff7f00;
  margin-bottom: 10px;
}
.hero p {
  font-size: 18px;
  color: black;
  margin-bottom: 20px;
}
.search-bar {
  background: #f9f9f9;
  width: 80%;
  padding: 10px;
  font-size: 16px;
  border: 1px solid black;
  border-radius: 8px;
  outline: none;
  margin-bottom: 20px;
}
.search-bar:focus {
  border-color: orangered;
}
.image-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 24px;
}
.image-container {
  position: relative;
  overflow: hidden;
  border-radius: 16px;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.image-container:hover {
  transform: scale(1.05);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
}
.recipe-image {
  width: 100%;
  height: 260px;
  object-fit: cover;
  border-radius: 16px;
}
.image-overlay {
  position: absolute;
  bottom: 0;
  width: 100%;
  background: linear-gradient(to top, rgba(255, 127, 0, 0.7), transparent);
  padding: 10px 0;
  text-align: center;
}
.image-text {
  color: #fff;
  font-size: 18px;
  font-weight: 600;
  text-shadow: 1px 1px 5px rgba(0, 0, 0, 0.5);
}
</style>

