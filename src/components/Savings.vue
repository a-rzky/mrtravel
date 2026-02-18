<template>
  <section id="tabungan" class="py-24 bg-emerald-950 relative overflow-hidden">
    <div class="absolute inset-0 opacity-5">
      <svg class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <pattern id="hex" x="0" y="0" width="60" height="52" patternUnits="userSpaceOnUse">
            <path d="M30 2 L58 17 L58 47 L30 62 L2 47 L2 17 Z" fill="none" stroke="#c98a0f" stroke-width="1"/>
          </pattern>
        </defs>
        <rect width="100%" height="100%" fill="url(#hex)"/>
      </svg>
    </div>
    <div class="absolute top-0 left-0 right-0 h-px bg-gradient-to-r from-transparent via-gold-500/50 to-transparent"></div>

    <div class="container mx-auto px-6 relative">
      <div class="text-center mb-14">
        <div class="section-tag justify-center text-gold-400 mb-4">
          <span class="w-8 h-px bg-gold-500 inline-block"></span>
          Program Tabungan
          <span class="w-8 h-px bg-gold-500 inline-block"></span>
        </div>
        <h2 class="font-display text-4xl md:text-5xl text-white mb-4">Mulai Menabung Sekarang</h2>
        <p class="font-body text-white/60 max-w-lg mx-auto">
          Wujudkan impian ke Baitullah dengan cicilan ringan. Buka simpanan hari ini, berangkat sesuai kemampuan Anda.
        </p>
      </div>

      <div class="grid md:grid-cols-3 gap-8 max-w-5xl mx-auto">
        <div
          v-for="(plan, i) in plans"
          :key="i"
          :class="[
            'relative rounded-3xl overflow-hidden',
            plan.featured
              ? 'bg-gold-500 shadow-2xl shadow-gold-500/30 scale-105'
              : 'bg-white/10 border border-white/10 backdrop-blur-sm'
          ]"
        >
          <!-- Top accent -->
          <div v-if="plan.featured" class="absolute top-0 left-0 right-0 h-1 bg-white/30"></div>

          <div class="p-8">
            <div class="mb-6">
              <div class="font-body text-sm font-semibold mb-1" :class="plan.featured ? 'text-white/80' : 'text-gold-400'">
                {{ plan.category }}
              </div>
              <h3 class="font-display text-2xl font-bold mb-2" :class="plan.featured ? 'text-white' : 'text-white'">
                {{ plan.name }}
              </h3>
              <div class="flex items-end gap-1">
                <span class="font-body text-sm" :class="plan.featured ? 'text-white/80' : 'text-white/60'">Mulai dari</span>
              </div>
              <div class="font-display text-4xl font-bold mt-1" :class="plan.featured ? 'text-white' : 'text-gold-400'">
                {{ plan.price }}
              </div>
            </div>

            <div class="space-y-3 mb-8">
              <div
                v-for="feat in plan.features"
                :key="feat"
                class="flex items-start gap-3"
              >
                <svg class="w-4 h-4 flex-shrink-0 mt-0.5" :class="plan.featured ? 'text-white' : 'text-gold-400'" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"/>
                </svg>
                <span class="font-body text-sm" :class="plan.featured ? 'text-white/90' : 'text-white/70'">{{ feat }}</span>
              </div>
            </div>

            <a
              href="https://magnetrezekitravel.com/daftar/form.php"
              target="_blank"
              :class="[
                'w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-full font-body font-semibold text-sm transition-all duration-300',
                plan.featured
                  ? 'bg-white text-gold-700 hover:bg-gold-50'
                  : 'bg-gold-500 text-white hover:bg-gold-400'
              ]"
            >
              Daftar Sekarang
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const plans = [
  {
    category: 'Simpanan Umroh',
    name: 'Si Umar MR',
    price: 'Rp 1 Juta',
    featured: false,
    features: [
      'Mengisi link pendaftaran online',
      'Bebas kapan menabung berikutnya',
      'Bebas nominal setoran tabungan',
      'Bisa jadi DP pendaftaran MR Travel',
      'Admin Rp 50rb jika pembatalan',
    ],
  },
  {
    category: 'Tabungan Haji',
    name: 'Haji Khusus',
    price: 'Rp 2 Juta',
    featured: true,
    features: [
      'Isi form pendaftaran',
      'Akun online cek saldo kapanpun',
      'Daftarkan keluarga satu akun',
      'Group WA khusus tabungan haji',
      'Porsi Haji setara USD 4.750',
    ],
  },
  {
    category: 'Tabungan Haji',
    name: 'Haji Reguler',
    price: 'Rp 500 Ribu',
    featured: false,
    features: [
      'Isi form pendaftaran',
      'Akun online cek saldo kapanpun',
      'Daftarkan keluarga satu akun',
      'Group WA khusus tabungan haji',
      'Porsi Haji setara Rp 55 Juta',
    ],
  },
]
</script>
