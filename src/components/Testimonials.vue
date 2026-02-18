<template>
  <section class="py-24 bg-sand-50">
    <div class="container mx-auto px-6">
      <div class="text-center mb-14">
        <div class="section-tag justify-center mb-4">
          <span class="w-8 h-px bg-gold-500 inline-block"></span>
          Testimoni Jamaah
          <span class="w-8 h-px bg-gold-500 inline-block"></span>
        </div>
        <h2 class="section-title">Suara Para Jamaah</h2>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
        <div
          v-for="(t, i) in testimonials"
          :key="i"
          :class="[
            'rounded-3xl p-7 relative overflow-hidden card-hover',
            i === 1 ? 'bg-emerald-900 text-white md:row-span-2' : 'bg-white shadow-sm border border-gray-100'
          ]"
        >
          <!-- Quote mark -->
          <div :class="['font-display text-7xl leading-none -mt-4 -ml-1 mb-2 select-none', i === 1 ? 'text-gold-400/40' : 'text-gold-200']">"</div>

          <p :class="['font-body text-sm leading-relaxed mb-6', i === 1 ? 'text-white/85' : 'text-gray-600']">
            {{ t.quote }}
          </p>

          <!-- Stars -->
          <div class="flex gap-0.5 mb-4">
            <svg v-for="s in 5" :key="s" class="w-4 h-4 text-gold-400" fill="currentColor" viewBox="0 0 20 20">
              <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/>
            </svg>
          </div>

          <div class="flex items-center gap-3">
            <div :class="['w-10 h-10 rounded-full flex items-center justify-center font-display font-bold text-lg', i === 1 ? 'bg-gold-400/20 text-gold-300' : 'bg-gold-100 text-gold-600']">
              {{ t.name.charAt(0) }}
            </div>
            <div>
              <div :class="['font-body font-semibold text-sm', i === 1 ? 'text-white' : 'text-gray-900']">{{ t.name }}</div>
              <div :class="['font-body text-xs', i === 1 ? 'text-white/60' : 'text-gray-400']">{{ t.city }}</div>
            </div>
          </div>

          <!-- Decorative crescent for featured -->
          <div v-if="i === 1" class="absolute -bottom-6 -right-6 w-24 h-24 text-gold-400/10">
            <svg viewBox="0 0 100 100" fill="currentColor">
              <path d="M50 10 C25 10 5 30 5 55 C5 80 25 95 50 95 C38 85 30 72 30 55 C30 38 38 25 50 10 Z"/>
            </svg>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const testimonials = [
  {
    quote: 'Alhamdulillah perjalanan spiritual ini sangat luar biasa. Berada dalam komunitas pengamal Magnet Rezeki yang sangat baik, ramah, senantiasa ingin memuliakan orang lain.',
    name: 'Ucu Sulastri',
    city: 'Bogor',
  },
  {
    quote: 'Umroh bareng Magnet Rezeki Alhamdulillah luar biasa dahsyat. Pengalaman spiritualnya sudah terasa sejak di Indonesia sebelum berangkat. Saya merasa setiap momen dimaknai dengan dalam.',
    name: 'Ristianawati',
    city: 'Yogyakarta',
  },
  {
    quote: 'Di sini saya merasakan sesuatu yang sangat berbeda. Bisa merasakan: ooo … begini ya umroh yang sesungguhnya. Spiritualnya dapat, feel-nya juga dapat.',
    name: 'Anggriyani Eko S.',
    city: 'Semarang',
  },
  {
    quote: 'Super Camp Umroh bagus. Cukup intens mengawal jamaah. Menggunakan teknologi dalam komunikasi; handling ke customer juga bagus dan responsif.',
    name: 'Taufik',
    city: 'Balikpapan',
  },
]
</script>
