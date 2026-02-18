<template>
  <div id="app-root">
    <Navbar />
    <main>
      <Hero />
      <Features />
      <About />
      <Packages />
      <Destinations />
      <Savings />
      <Testimonials />
      <Team />
      <CtaBanner />
    </main>
    <Footer />
    <WhatsAppButton />
  </div>
</template>

<script setup>
import { onMounted } from 'vue'
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import Features from './components/Features.vue'
import About from './components/About.vue'
import Packages from './components/Packages.vue'
import Destinations from './components/Destinations.vue'
import Savings from './components/Savings.vue'
import Testimonials from './components/Testimonials.vue'
import Team from './components/Team.vue'
import CtaBanner from './components/CtaBanner.vue'
import Footer from './components/Footer.vue'
import WhatsAppButton from './components/WhatsAppButton.vue'

// Scroll animation observer
onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible')
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.1 }
  )
  document.querySelectorAll('.animate-on-scroll').forEach((el) => observer.observe(el))
})
</script>
