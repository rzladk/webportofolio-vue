<template>
  <div class="card-section" id="skill">
    <h1>My Skills</h1>
    <div class="card-container">
      <div class="card-skill">
        <div class="card-details">
          <div class="icon-group">
            <i class="fa-brands fa-html5"></i>
            <i class="fa-brands fa-css3"></i>
          </div>
          <h2 class="text-title">HTML & CSS</h2>
          <p class="text-body">
            Mampu membangun struktur dan tampilan web yang responsif, semantik,
            dan ramah SEO menggunakan HTML dan CSS.
          </p>
        </div>
        <button class="card-button">Pelajari</button>
      </div>

      <div class="card-skill">
        <div class="card-details">
          <div class="icon-group">
            <i class="fa-brands fa-js"></i>
            <i class="fa-brands fa-vuejs"></i>
          </div>
          <h2 class="text-title">JavaScript & Vue.js</h2>
          <p class="text-body">
            Menguasai logika pemrograman JavaScript serta pengembangan antarmuka
            interaktif dan dinamis menggunakan framework Vue.js.
          </p>
        </div>
        <button class="card-button">Pelajari</button>
      </div>

      <div class="card-skill">
        <div class="card-details">
          <div class="icon-group">
            <i class="fa-brands fa-php"></i>
            <i class="fa-brands fa-laravel"></i>
          </div>
          <h2 class="text-title">PHP & Laravel</h2>
          <p class="text-body">
            Menguasai logika pemrograman PHP serta pengembangan aplikasi web
            menggunakan framework Laravel.
          </p>
        </div>
        <button class="card-button">Pelajari</button>
      </div>

      <div class="card-skill">
        <div class="card-details">
          <div class="icon-group">
            <i class="fa fa-database"></i>
          </div>
          <h2 class="text-title">MySQL & PostgreSQL</h2>
          <p class="text-body">
            Mampu merancang dan mengelola database relasional secara efisien
            menggunakan MySQL dan PostgreSQL untuk berbagai kebutuhan aplikasi.
          </p>
        </div>
        <button class="card-button">Pelajari</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Skills",
};
</script>
