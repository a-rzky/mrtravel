<template>
  <section class="py-20 bg-emerald-950 relative overflow-hidden">
    <!-- Decorative top border -->
    <div class="absolute top-0 left-0 right-0 h-px bg-gradient-to-r from-transparent via-gold-500/50 to-transparent"></div>

    <div class="container mx-auto px-6">
      <div class="grid grid-cols-2 md:grid-cols-4 gap-0 divide-x divide-white/10">
        <div
          v-for="(feature, i) in features"
          :key="i"
          class="flex flex-col items-center text-center px-6 md:px-10 py-4 group"
        >
          <div class="w-12 h-12 mb-4 rounded-2xl bg-gold-500/15 border border-gold-500/20 flex items-center justify-center text-gold-400 group-hover:bg-gold-500/25 transition-colors">
            <component :is="'svg'" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" :d="feature.icon"/>
            </component>
          </div>
          <div class="font-display text-white text-base font-semibold leading-tight mb-1">{{ feature.title }}</div>
          <div class="font-body text-white/50 text-xs">{{ feature.desc }}</div>
        </div>
      </div>
    </div>

    <div class="absolute bottom-0 left-0 right-0 h-px bg-gradient-to-r from-transparent via-gold-500/50 to-transparent"></div>
  </section>
</template>

<script setup>
const features = [
  {
    title: 'Umroh Plus Ilmu MR',
    desc: 'Training Magnet Rezeki langsung di Baitullah',
    icon: 'M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z'
  },
  {
    title: 'Tour Leader CTMR',
    desc: 'Certified Trainer Magnet Rezeki',
    icon: 'M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z'
  },
  {
    title: 'Ustadz Mumpuni',
    desc: 'Pembimbing ibadah berpengalaman',
    icon: 'M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253'
  },
  {
    title: 'Sistem Digital',
    desc: 'Informasi saldo & pembayaran online',
    icon: 'M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z'
  },
]
</script>
