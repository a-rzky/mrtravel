<template>
  <section id="destinasi" class="py-24 bg-white">
    <div class="container mx-auto px-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-14 gap-6">
        <div>
          <div class="section-tag mb-4">
            <span class="w-8 h-px bg-gold-500 inline-block"></span>
            Destinasi Kami
          </div>
          <h2 class="section-title">
            Bumi Allah yang
            <span class="text-gold-600 italic"> Indah</span>
          </h2>
        </div>
        <p class="font-body text-gray-500 max-w-sm text-right leading-relaxed">
          Dari tanah suci Makkah hingga peninggalan peradaban Islam di berbagai penjuru dunia.
        </p>
      </div>

      <!-- Destination Grid -->
      <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-4">
        <div
          v-for="(dest, i) in destinations"
          :key="i"
          :class="[
            'relative rounded-2xl overflow-hidden cursor-pointer group',
            dest.large ? 'col-span-2 row-span-2 md:col-span-2' : 'col-span-1'
          ]"
          :style="{ minHeight: dest.large ? '280px' : '160px' }"
        >
          <div :class="['absolute inset-0 flex flex-col items-center justify-center', dest.bgClass]">
            <div class="text-5xl mb-1 group-hover:scale-110 transition-transform duration-300">{{ dest.emoji }}</div>
          </div>
          <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-black/20 to-transparent group-hover:from-black/80 transition-all duration-300"></div>
          <div class="absolute bottom-0 left-0 right-0 p-4">
            <div class="font-display text-white font-bold" :class="dest.large ? 'text-2xl' : 'text-base'">
              {{ dest.name }}
            </div>
            <div class="font-body text-gold-300 text-xs mt-0.5">{{ dest.tours }} Program</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const destinations = [
  {
    name: 'Makkah',
    emoji: '🕋',
    bgClass: 'bg-gradient-to-br from-emerald-900 to-emerald-700',
    tours: 12,
    large: true,
  },
  {
    name: 'Madinah',
    emoji: '🕌',
    bgClass: 'bg-gradient-to-br from-emerald-700 to-teal-700',
    tours: 12,
    large: false,
  },
  {
    name: 'Al-Aqsha',
    emoji: '⛪',
    bgClass: 'bg-gradient-to-br from-stone-700 to-stone-900',
    tours: 1,
    large: false,
  },
  {
    name: 'Turkiye',
    emoji: '🌙',
    bgClass: 'bg-gradient-to-br from-red-800 to-red-950',
    tours: 2,
    large: false,
  },
  {
    name: 'Mesir',
    emoji: '🏛️',
    bgClass: 'bg-gradient-to-br from-amber-700 to-amber-900',
    tours: 1,
    large: false,
  },
  {
    name: 'Jordan',
    emoji: '🏔️',
    bgClass: 'bg-gradient-to-br from-sand-600 to-sand-800',
    tours: 1,
    large: false,
  },
]
</script>
