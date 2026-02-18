<template>
  <section id="paket" class="py-24 bg-gray-50 relative overflow-hidden">
    <div class="absolute inset-0 bg-geometric opacity-50"></div>

    <div class="container mx-auto px-6 relative">
      <!-- Section header -->
      <div class="text-center mb-16">
        <div class="section-tag justify-center mb-4">
          <span class="w-8 h-px bg-gold-500 inline-block"></span>
          Explore Our Offerings
          <span class="w-8 h-px bg-gold-500 inline-block"></span>
        </div>
        <h2 class="section-title mb-4">Paket MR Travel</h2>
        <p class="font-body text-gray-500 max-w-xl mx-auto">
          Setiap perjalanan ibadah dimaknai dengan ilmu Magnet Rezeki — menyentuh hati dengan makna dan hikmah yang mendalam.
        </p>
      </div>

      <!-- Package Cards -->
      <div class="grid md:grid-cols-3 gap-8">
        <div
          v-for="(pkg, i) in packages"
          :key="i"
          :class="[
            'relative rounded-3xl overflow-hidden shadow-lg card-hover group cursor-pointer',
            pkg.featured ? 'ring-2 ring-gold-400' : ''
          ]"
        >
          <!-- Image/Gradient Background -->
          <div :class="['h-56 relative', pkg.bgClass]">
            <div class="absolute inset-0 flex flex-col items-center justify-center">
              <div class="text-6xl mb-2">{{ pkg.emoji }}</div>
            </div>
            <!-- Featured badge -->
            <div v-if="pkg.featured" class="absolute top-4 right-4 bg-gold-500 text-white text-xs font-body font-bold px-3 py-1 rounded-full">
              Populer
            </div>
            <!-- Overlay -->
            <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent"></div>
            <div class="absolute bottom-4 left-5">
              <div class="font-display text-white text-2xl font-bold">{{ pkg.name }}</div>
            </div>
          </div>

          <!-- Content -->
          <div class="bg-white p-6">
            <p class="font-body text-gray-600 text-sm leading-relaxed mb-5">{{ pkg.desc }}</p>

            <div class="space-y-2 mb-6">
              <div
                v-for="feature in pkg.features"
                :key="feature"
                class="flex items-center gap-2 text-sm font-body text-gray-700"
              >
                <svg class="w-4 h-4 text-gold-500 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"/>
                </svg>
                {{ feature }}
              </div>
            </div>

            <a :href="pkg.href" class="btn-ghost w-full justify-center text-sm">
              Selengkapnya
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
              </svg>
            </a>
          </div>
        </div>
      </div>

      <!-- Program Schedule -->
      <div class="mt-20">
        <div class="text-center mb-10">
          <div class="section-tag justify-center mb-3">
            <span class="w-8 h-px bg-gold-500 inline-block"></span>
            Jadwal Keberangkatan
            <span class="w-8 h-px bg-gold-500 inline-block"></span>
          </div>
          <h3 class="font-display text-3xl text-gray-900">Program Mendatang</h3>
        </div>

        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-5">
          <div
            v-for="(program, i) in programs"
            :key="i"
            class="bg-white rounded-2xl p-5 shadow-sm border border-gray-100 card-hover"
          >
            <div class="flex items-start gap-4">
              <div class="flex-shrink-0 text-center bg-emerald-950 text-white rounded-xl p-3 w-16">
                <div class="font-display text-2xl font-bold leading-none">{{ program.day }}</div>
                <div class="font-body text-xs text-gold-400 mt-0.5">{{ program.month }}</div>
              </div>
              <div class="flex-1 min-w-0">
                <div class="font-body text-xs text-gold-600 font-semibold mb-1">{{ program.duration }}</div>
                <div class="font-display text-gray-900 font-semibold text-sm leading-snug">{{ program.title }}</div>
                <div class="font-body text-gray-400 text-xs mt-1">{{ program.airline }}</div>
              </div>
            </div>
            <a
              href="https://api.whatsapp.com/send?phone=6282260008541"
              target="_blank"
              class="mt-4 w-full inline-flex items-center justify-center gap-1 text-xs font-body font-semibold text-emerald-700 hover:text-gold-600 transition-colors"
            >
              Daftar Sekarang →
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const packages = [
  {
    name: 'Umroh',
    emoji: '🕋',
    bgClass: 'bg-gradient-to-br from-emerald-800 to-emerald-950',
    desc: 'Perjalanan cinta ke Baitullah lebih hikmat dan bermakna bersama Magnet Rezeki. Dapatkan pengalaman spiritual yang sesungguhnya.',
    features: [
      'Super Camp Umroh',
      'Umroh Private Training',
      'Umroh Plus Destinasi',
      'Training Ilmu Magnet Rezeki',
    ],
    href: '#',
    featured: false,
  },
  {
    name: 'Haji',
    emoji: '☪️',
    bgClass: 'bg-gradient-to-br from-gold-600 to-gold-800',
    desc: 'Perjalanan Haji sesuai syariat dan dimaknai dengan nilai spiritualnya. Wujudkan impian menunaikan Rukun Islam ke-5.',
    features: [
      'Haji Khusus (ONH Plus)',
      'Haji Reguler',
      'Pendampingan Penuh',
      'Ustadz Pembimbing Berpengalaman',
    ],
    href: '#',
    featured: true,
  },
  {
    name: 'Jelajah Dunia',
    emoji: '🌍',
    bgClass: 'bg-gradient-to-br from-sand-600 to-sand-800',
    desc: 'Menjelajahi bumi Allah lebih tenang dan nyaman bersama Magnet Rezeki. Destinasi bersejarah penuh makna.',
    features: [
      'Mesir, Aqsha & Jordan',
      'Turkiye Dream Journey',
      'Tour Leader Berpengalaman',
      'Kajian Tematik di Tiap Lokasi',
    ],
    href: '#',
    featured: false,
  },
]

const programs = [
  { day: '11', month: 'Jul 2025', duration: '1+9 Hari', title: 'Umroh + Private Training', airline: 'Garuda Indonesia · Direct Jeddah' },
  { day: '20', month: 'Agt 2025', duration: '1+9 Hari', title: 'Umroh + Private Training', airline: 'Saudia Airlines · Direct Madinah' },
  { day: '19', month: 'Sep 2025', duration: '1+9 Hari', title: 'Umroh + Private Training', airline: 'Saudia Airlines · Direct Jeddah' },
  { day: '08', month: 'Okt 2025', duration: '1+12 Hari', title: 'Super Camp Umroh MR', airline: 'Garuda Indonesia · Direct Madinah' },
]
</script>
