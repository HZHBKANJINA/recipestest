<template>
  <div>

    <div class="hero-section">
      <div class="hero-text">
        <h1>Ideja za recepte</h1>
        <p>Ovdje prikazujemo preporuke za neka jela</p>
      </div>
    </div>


    <div class="content-section">
      <h2>Nove ideje</h2>
      <p>
        Burek od sjeckane teletine i svinjetine pod pekom
      </p>
      <p>
        Domaći kebab od svinjetine i teletine
      </p>
      <p>
        Ćevapi od svinjetine i teletine
      </p>
      <p>
        Miješano meso od svinjetine i teletine
      </p>
    </div>
  </div>
</template>

<script setup>

</script>

<style scoped>

.hero-section {
  background-image: url('@/images/tost.webp');
  background-size: cover;
  background-position: center;
  height: 70vh;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  font-family: Poppins, sans-serif;
}

.hero-text h1 {
  font-size: 3rem;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 2px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.7);
  transition: box-shadow 0.3s ease, text-shadow 0.3s ease;
}

.hero-text p {
  font-size: 1.5rem;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.7);
  transition: box-shadow 0.3s ease, text-shadow 0.3s ease;
}


.content-section {
  padding: 30px;
  font-family: Poppins, sans-serif;
  background-color: #f9f9f9;
  color: black;
}

.content-section h2 {
  font-size: 2rem;
  margin-bottom: 20px;
  font-size: 45px;
}

.content-section p {
  font-size: 1.2rem;
  line-height: 1.6;
  margin-bottom: 15px;
  font-size: 25px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}
</style>