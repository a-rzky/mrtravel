<template>
  <section id="tentang" class="py-24 bg-white relative overflow-hidden">
    <!-- Background decor -->
    <div class="absolute right-0 top-0 w-1/2 h-full bg-sand-50/50 clip-diagonal hidden lg:block"></div>

    <div class="container mx-auto px-6">
      <div class="grid lg:grid-cols-2 gap-16 items-center">
        <!-- Visual side -->
        <div class="relative">
          <div class="relative grid grid-cols-12 grid-rows-6 gap-3 h-[480px]">
            <!-- Main image placeholder (Makkah) -->
            <div class="col-span-8 row-span-4 rounded-3xl overflow-hidden bg-gradient-to-br from-emerald-800 to-emerald-950 flex items-center justify-center relative shadow-2xl">
              <div class="absolute inset-0 opacity-20">
                <svg viewBox="0 0 400 300" class="w-full h-full" fill="none">
                  <!-- Kaaba representation -->
                  <rect x="150" y="120" width="100" height="80" fill="#d4bf96" rx="4"/>
                  <rect x="170" y="140" width="60" height="60" fill="#1a1a1a"/>
                  <path d="M120 200 L280 200" stroke="#c98a0f" stroke-width="2"/>
                  <!-- Tawaf circles -->
                  <circle cx="200" cy="160" r="80" stroke="#c98a0f" stroke-width="0.5" opacity="0.5" stroke-dasharray="4 4"/>
                  <circle cx="200" cy="160" r="100" stroke="#c98a0f" stroke-width="0.5" opacity="0.4" stroke-dasharray="4 4"/>
                  <circle cx="200" cy="160" r="120" stroke="#c98a0f" stroke-width="0.5" opacity="0.3" stroke-dasharray="4 4"/>
                </svg>
              </div>
              <div class="relative text-center px-6">
                <div class="font-display text-5xl text-gold-400 font-bold">🕋</div>
                <div class="font-display text-white text-xl mt-2">Makkah Al-Mukarramah</div>
                <div class="font-body text-white/60 text-sm mt-1">Pusat Ibadah Umat Islam</div>
              </div>
            </div>

            <!-- Secondary card - Stats -->
            <div class="col-span-4 row-span-2 rounded-2xl bg-gold-500 flex flex-col items-center justify-center shadow-xl">
              <div class="font-display text-4xl text-white font-bold">1000+</div>
              <div class="font-body text-white/80 text-xs mt-1">Jamaah Terlayani</div>
            </div>

            <!-- Third card - Year -->
            <div class="col-span-4 row-span-2 rounded-2xl bg-emerald-700 flex flex-col items-center justify-center shadow-xl">
              <div class="font-display text-4xl text-white font-bold">2020</div>
              <div class="font-body text-white/80 text-xs mt-1">Berdiri Sejak</div>
            </div>

            <!-- Bottom banner -->
            <div class="col-span-12 row-span-2 rounded-2xl bg-sand-50 border border-sand-200 flex items-center gap-4 px-6 shadow">
              <div class="w-10 h-10 bg-gold-100 rounded-xl flex items-center justify-center flex-shrink-0">
                <svg class="w-5 h-5 text-gold-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                </svg>
              </div>
              <div>
                <div class="font-body text-sm font-semibold text-gray-800">Izin Resmi PPIU</div>
                <div class="font-body text-xs text-gray-500">PT Khoirur Rooziqiin Wisata · No. 05092301713430003</div>
              </div>
            </div>
          </div>

          <!-- Floating badge -->
          <div class="absolute -top-4 -right-4 w-20 h-20 bg-gold-500 rounded-full flex flex-col items-center justify-center text-white shadow-xl animate-float">
            <div class="font-display text-lg font-bold leading-none">125rb</div>
            <div class="font-body text-xs text-gold-200">Komunitas</div>
          </div>
        </div>

        <!-- Content side -->
        <div>
          <div class="section-tag mb-4">
            <span class="w-8 h-px bg-gold-500 inline-block"></span>
            Tentang Kami
          </div>
          <h2 class="section-title mb-6">
            Umroh & Haji
            <span class="block text-gold-600 italic">yang Bermakna</span>
          </h2>
          <p class="font-body text-gray-600 text-lg leading-relaxed mb-6">
            Magnet Rezeki Travel telah berpengalaman menyelenggarakan ibadah umroh sejak tahun 2020.
            Keunikan kami: perjalanan umroh sekaligus menjadi jalan dakwah ilmu <strong>Magnet Rezeki</strong> yang digagas Ust. Nasrullah.
          </p>
          <p class="font-body text-gray-600 leading-relaxed mb-8">
            Jamaah tidak hanya dibimbing dengan ilmu manasik, tetapi juga belajar dan mempraktikkan ilmu Magnet Rezeki — menarik rezeki dahsyat dengan cara ALLAH. Tour Leader kami adalah para <em>Certified Trainer Magnet Rezeki</em> (CTMR), sedangkan pembimbing ibadah adalah ustadz yang mumpuni dan berpengalaman.
          </p>

          <div class="grid grid-cols-2 gap-4 mb-10">
            <div v-for="point in points" :key="point" class="flex items-start gap-3">
              <div class="w-5 h-5 rounded-full bg-gold-100 flex items-center justify-center flex-shrink-0 mt-0.5">
                <svg class="w-3 h-3 text-gold-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7"/>
                </svg>
              </div>
              <span class="font-body text-gray-700 text-sm">{{ point }}</span>
            </div>
          </div>

          <a
            href="https://api.whatsapp.com/send?phone=6282260008541"
            target="_blank"
            class="btn-primary"
          >
            Konsultasi Gratis
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const points = [
  'Tour Leader Berpengalaman & CTMR',
  'Ilmu Magnet Rezeki di Baitullah',
  'Ustadz Mumpuni & Berdedikasi',
  '1000+ Jamaah Puas',
  'Bimbingan Live via Aplikasi',
  'Pendampingan di Raudhah',
]
</script>
