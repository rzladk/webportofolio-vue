<template>
  <Navbar />
  <Hero />
  <About />
  <Project />
  <Skills />
  <Contact />
  <Footer />
</template>

<script setup>
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Project from './components/Project.vue'
import Skills from './components/Skills.vue'
import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'
</script>

<style>
@import './assets/styles/index.css';
</style>