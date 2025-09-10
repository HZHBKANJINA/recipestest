<template>
  <div class="container">
    <header class="header">
      <h1 class="naslov">Dobrodošli da pogledate nove recepte</h1>
      <div class="prijava">
        <p v-if="isLoggedIn" class="welcome">Pozdrav, {{ userName }}! 😊</p>

        <button v-if="isLoggedIn" @click="handleLogout" class="logout-button">ODJAVA</button>

        <router-link v-else to="/auth" class="login-button">PRIJAVA</router-link>
      </div>
    </header>

    <div class="content">
      <div class="left-section">
        <h2>KOMENTARI</h2>

        <div class="review-section">
          <h2>Ostavite komentar i ocjenu</h2>
          <textarea v-model="comment" placeholder="Napišite komentar..." class="comment-box"></textarea>

          <div class="rating">
            <span
              v-for="star in 5"
              :key="star"
              @click="rating = star"
              :class="{ 'selected': star <= rating }"
            >&#9733;</span>
          </div>

          <button @click="submitReview">Pošalji</button>
          <p v-if="submitted" class="thank-you">Hvala Vam! 😊</p>
        </div>

        <div class="comment-list">
          <h3>Najnoviji komentari</h3>
          <div v-for="(rev, index) in reviews" :key="index" class="comment">
            <strong>{{ rev.user }}</strong> - {{ rev.rating }}★
            <p>{{ rev.text }}</p>
            <small>{{ rev.timestamp }}</small>
          </div>
        </div>

        <h2>GALERIJA SLIKA</h2>
        <div class="image-grid">
          <img v-for="(item, index) in items" :key="index" :src="item.image" alt="Slika" class="small-image" />
        </div>
      </div>

      <div class="right-section">
        <h2>RECEPTI</h2>
        <div class="main-image-container">
          <transition name="fade" mode="out-in">
            <img v-if="items.length > 0 && items[currentIndex]" :src="items[currentIndex].image" alt="Glavna slika" class="main-image" />
          </transition>
          <p class="recipe-title">{{ items[currentIndex].title }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import { defineEmits } from 'vue';
import { useRouter } from "vue-router";

defineEmits(['submit']);
import burek from '@/images/Burek-pita.jpg';
import cevapi from '@/images/CevabzinicaKorzo2.jpg';
import chickenburger from '@/images/chickenburger.jpg';
import kebab from '@/images/kebab.jpeg';
import kombinacija from '@/images/kombinacija.jpg';
import sudzukice from '@/images/sudzukice.jpg';
import mijesano from '@/images/mijesano.jpg';

const items = ref([
  { image: burek, title: "Burek" },
  { image: cevapi, title: "Ćevapi" },
  { image: chickenburger, title: "Chickenburger" },
  { image: kebab, title: "Kebab" },
  { image: kombinacija, title: "Kombinacija" },
  { image: sudzukice, title: "Sudžukice" },
  { image: mijesano, title: "Miješano meso" },
]);

const currentIndex = ref(0);
const router = useRouter();
let interval = null;

const userName = ref(localStorage.getItem("userName") || "Korisnik");
const isLoggedIn = ref(!!localStorage.getItem("userName"));
const comment = ref("");
const rating = ref(0);
const submitted = ref(false);
const reviews = ref([]);

const handleLogout = () => {
  localStorage.removeItem("userName");
  isLoggedIn.value = false;
  userName.value = "Korisnik";
  router.push("/auth");
};

onMounted(() => {
  if (items.value.length > 0) {
    interval = setInterval(() => {
      currentIndex.value = (currentIndex.value + 1) % items.value.length;
    }, 3000);
  }
});

onUnmounted(() => {
  if (interval) {
    clearInterval(interval);
  }
});

const submitReview = () => {
  if (comment.value.trim() && rating.value > 0) {
    const currentDateTime = new Date();
    const formattedDate = currentDateTime.toLocaleString();

    reviews.value.unshift({
      user: userName.value,
      text: comment.value,
      rating: rating.value,
      timestamp: formattedDate,
    });

    submitted.value = true;
    setTimeout(() => (submitted.value = false), 3000);
    comment.value = "";
    rating.value = 0;
  }
};
</script>

<style scoped>
.container {
  width: 100%;
  padding: 20px;
  font-family: "Poppins", sans-serif;
  color: #333;
  background-color: rgba(255, 255, 255, 0.5);
}
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: orange;
  padding: 20px;
  font-size: 24px;
  font-weight: bold;
  margin-top: 70px;
  border-radius: 30px;
  height: 80px;
}
.naslov {
  margin: 0;
  font-size: 40px;
  color: whitesmoke;
}
.prijava {
  display: flex;
  align-items: center;
  gap: 15px;
  font-size: 20px;
}
.login-button {
  padding: 10px 20px;
  background-color: white;
  color: #ff6f00;
  text-decoration: none;
  border-radius: 20px;
}
.content {
  display: inline-flex;
  gap: 20px;
  margin-top: 20px;
  width: 100%;
}
.left-section {
  flex: 2;
  padding: 20px;
  background: #f8f8f8;
  border-radius: 10px;
}
.review-section {
  padding: 15px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
  margin-bottom: 20px;
  margin-top: 20px;
}
.comment-box {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  margin-bottom: 10px;
  resize: none;
}
.rating {
  display: flex;
  gap: 5px;
  font-size: 24px;
  cursor: pointer;
}
.rating .selected {
  color: gold;
}
button {
  padding: 10px 15px;
  background: orange;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
.thank-you {
  color: green;
  font-weight: bold;
  font-size: x-large;
  margin-top: 10px;
}
.comment-list {
  margin-top: 20px;
  background: white;
  padding: 10px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
  margin-bottom: 20px;
}
.comment {
  border-bottom: 1px solid #ddd;
  padding: 10px 0;
}
.comment:last-child {
  border-bottom: none;
}
small {
  display: block;
  font-size: 12px;
  color: #888;
}
.right-section {
  flex: 3;
  padding: 20px;
  background: white;
  border-radius: 10px;
}
.main-image-container {
  position: relative;
  width: 100%;
  text-align: center;
}
.main-image {
  width: 100%;
  max-height: 400px;
  object-fit: cover;
  border-radius: 10px;
}
.image-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  margin-top: 30px;
}
.small-image {
  width: 250px;
  height: 200px;
  border-radius: 5px;
  object-fit: cover;
}
.welcome, .logout-button {
  display: flex;
  align-items: center;
  height: 40px;
  justify-content: center;
  padding: 0 10px;
  background-color: antiquewhite;
  border-radius: 20px;
}
.logout-button {
  background-color: #ff6f00;
  color: white;
  font-family: Poppins,Serif;
  font-weight: bold;
  font-size: 20px;
}
.featured-recipes li{
  background: orange;
  color: white;
  padding: 10px;
  margin: 5px 0;
  border-radius: 5px;
  font-weight: bold;
}
.recipe-section {
  display: flex;
  flex-direction: row;
  gap: 10px;
  padding: 10px;
  border-radius: 5px;
  margin-top: 5px;
  width: 100%;
  font-size: 20px;
}
.recipe-card {
  background: #f8f8f8;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
  text-align: center;
}
.recipe-image {
  width: 500px;
  height: 50%;
  border-radius: 10px;
  margin-bottom: 15px;
  object-fit: cover;
}
.recipe-box {
  background: #fff;
  padding: 30px;
  border-radius: 5px;
  box-shadow: 0 0 5px rgba(0, 0, 0, 0.1);
  width: 100%;
}
h2{
  margin-bottom: 10px;
  font-size: 30px;
}
h3{
  color: black;
  font-size: 20px;
}
p{
  color: black;
}
.recipe-title {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(0, 0, 0, 0.6);
  color: white;
  padding: 5px 10px;
  border-radius: 5px;
  font-size: 25px;
  text-align: center;
  width: max-content;
  font-style: italic;
}
</style>