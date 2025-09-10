<template>
  <div class="container">
    <div class="content">

      <div class="left-section">
        <div class="hero">
          <img :src="receptImage" alt="Recept" class="hero-image" />
          <div class="hero-text">
            <h1>{{ receptTitle }}</h1>
            <p>{{ receptDetails }}</p>
          </div>
        </div>
      </div>

      <div class="right-section">
        <div class="section">
          <h2>Sastojci</h2>
          <p class="servings">Za obiteljsko okupljanje</p>
          <ul>
            <li v-for="(sastojak, index) in recept.sastojci" :key="index" class="ingredient-item">{{ sastojak }}</li>
          </ul>
        </div>

        <div class="section">
          <h2>Postupak</h2>
          <p>{{ recept.postupak }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { useRoute } from 'vue-router';
import burek from '@/images/Burek-pita.jpg';
import chickenburger from '@/images/chickenburger.jpg';


const route = useRoute();
const receptId = route.params.id;

const recipes = [
  {
    id: '1',
    title: 'Chicken Burger',
    details: 'Burger od paniranog pilećeg filea',
    image: chickenburger,
    sastojci: [
      '1kg brašna',
      '20gr kvasca',
      '200ml vode za kvasac',
      'mala kasika šećera',
      '50ml ulja',
      'dva domaća jajeta',
      'pola praška za pecivo',
      '2 male kasike soli',
    ],
    postupak: '1. Napraviti lepinje  brašno kvasac...,zatim ispeći ih. 2.Pileće filete isjeći u kvadratnom obliku,panirati ih u jaja brašno i prezlo. 3. Ispeći filete i staviti u vruće lepinje 4.Dodati priloge'
  },
  {
    id: '2',
    title: 'Burek',
    details: 'Burek od sjeckane teletine ispod peke',
    image: burek,
    sastojci: [
     'brašno',
     'ulje',
     'krompir',
     'luk',
     'teletina',
     'svinjetina',
     'papar',
     'sol',
     'voda'
    ],
    postupak: '1 Potkuhati tijesto za pitu, 2. Dodati sastojke krompir,luk,meso i pomiješati 3. Razviti i ispeći'
  },
];
const recept = recipes.find(r => r.id === receptId);
const receptTitle = recept ? recept.title : 'Recept nije pronađen';
const receptDetails = recept ? recept.details : '';
const receptImage = recept ? recept.image : '';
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
  margin-top: 80px;
}
.content {
  display: flex;
  gap: 40px;
}
.left-section {
  flex: 1;
  display: flex;
  justify-content: center;
  padding: 50px;
}
.hero {
  position: relative;
  text-align: center;
  border-radius: 12px;
  overflow: hidden;
  width: 100%;
}
.hero-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}
.hero-text {
  position: absolute;
  bottom: 20px;
  left: 20px;
  background: rgba(0, 0, 0, 0.5);
  color: white;
  padding: 15px;
  border-radius: 8px;
}
h1 {
  font-size: 36px;
  margin: 0;
}
p {
  font-size: 16px;
}
.right-section {
  flex: 1;
}
.section {
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  margin-bottom: 20px;
}
h2 {
  font-size: 24px;
  color: #e74c3c;
}
.servings {
  font-size: 14px;
  color: #777;
  margin-bottom: 10px;
}
ul {
  list-style: none;
  padding: 0;
}
li {
  background: #f8f8f8;
  padding: 10px;
  border-radius: 4px;
  margin-bottom: 5px;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
li:hover {
  transform: scale(1.1);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}
@media (max-width: 768px) {
  .content {
    flex-direction: column;
  }
  .hero-text {
    font-size: 14px;
    padding: 10px;
  }
  h1 {
    font-size: 28px;
  }
  .section {
    padding: 10px;
  }
}
</style>