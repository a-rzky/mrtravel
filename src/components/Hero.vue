<template>
  <section class="relative min-h-screen flex items-center overflow-hidden">
    <!-- Background with gradient overlay -->
    <div class="absolute inset-0 bg-emerald-950">
      <!-- Animated geometric pattern overlay -->
      <div class="absolute inset-0 opacity-10">
        <svg class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <pattern id="islamic-pattern" x="0" y="0" width="80" height="80" patternUnits="userSpaceOnUse">
              <path d="M40 5 L75 25 L75 55 L40 75 L5 55 L5 25 Z" fill="none" stroke="#c98a0f" stroke-width="0.8"/>
              <circle cx="40" cy="40" r="15" fill="none" stroke="#c98a0f" stroke-width="0.6"/>
              <path d="M40 0 L40 80 M0 40 L80 40" stroke="#c98a0f" stroke-width="0.3"/>
            </pattern>
          </defs>
          <rect width="100%" height="100%" fill="url(#islamic-pattern)"/>
        </svg>
      </div>

      <!-- Gradient radial glow -->
      <div class="absolute top-1/3 left-1/4 w-96 h-96 bg-gold-500/10 rounded-full blur-3xl"></div>
      <div class="absolute bottom-1/4 right-1/4 w-80 h-80 bg-emerald-400/10 rounded-full blur-3xl"></div>
    </div>

    <!-- Kaaba silhouette illustration -->
    <div class="absolute right-0 bottom-0 w-full md:w-1/2 h-full opacity-20 md:opacity-30 pointer-events-none select-none flex items-end justify-end overflow-hidden">
      <svg viewBox="0 0 500 400" class="w-full max-w-xl" fill="none" xmlns="http://www.w3.org/2000/svg">
        <!-- Masjidil Haram silhouette -->
        <path d="M200 350 L200 200 L220 180 L220 100 L230 80 L240 100 L240 180 L260 200 L260 350 Z" fill="#d4bf96" opacity="0.6"/>
        <path d="M220 80 L230 60 L240 80" fill="#d4bf96" opacity="0.6"/>
        <rect x="220" y="55" width="3" height="15" fill="#c98a0f"/>
        <circle cx="221.5" cy="52" r="4" fill="none" stroke="#c98a0f" stroke-width="1.5"/>
        <!-- Minarets right -->
        <rect x="280" y="150" width="18" height="200" fill="#d4bf96" opacity="0.5"/>
        <path d="M280 150 L289 130 L298 150 Z" fill="#c98a0f" opacity="0.7"/>
        <circle cx="289" cy="127" r="5" fill="none" stroke="#c98a0f" stroke-width="1.5" opacity="0.8"/>
        <!-- Minarets left -->
        <rect x="160" y="150" width="18" height="200" fill="#d4bf96" opacity="0.5"/>
        <path d="M160 150 L169 130 L178 150 Z" fill="#c98a0f" opacity="0.7"/>
        <circle cx="169" cy="127" r="5" fill="none" stroke="#c98a0f" stroke-width="1.5" opacity="0.8"/>
        <!-- Moon and star -->
        <path d="M450 60 C445 50 445 40 450 35 C440 38 435 48 440 58 C443 65 452 68 460 65 C455 65 450 68 450 60 Z" fill="#c98a0f" opacity="0.8"/>
        <polygon points="420,30 422,37 430,37 424,42 426,50 420,45 414,50 416,42 410,37 418,37" fill="#c98a0f" opacity="0.6"/>
      </svg>
    </div>

    <!-- Content -->
    <div class="relative z-10 container mx-auto px-6 py-24 md:py-32">
      <div class="max-w-3xl">
        <!-- Badge -->
        <div class="inline-flex items-center gap-2 bg-gold-500/20 border border-gold-500/30 text-gold-300 text-xs font-body font-semibold tracking-widest uppercase px-4 py-2 rounded-full mb-8 animate-fade-in">
          <span class="w-1.5 h-1.5 bg-gold-400 rounded-full animate-pulse"></span>
          Izin PPIU No. 05092301713430003
        </div>

        <!-- Headline -->
        <h1 class="font-display text-5xl md:text-7xl text-white leading-[1.1] mb-6 animate-slide-up">
          Perjalanan Ibadah
          <span class="block text-gold-400">yang Bermakna</span>
        </h1>

        <!-- Tagline -->
        <p class="font-body text-white/70 text-lg md:text-xl mb-4 animate-slide-up" style="animation-delay: 0.1s">
          Makbul · Mabrur · Maunah
        </p>
        <p class="font-body text-white/60 text-base md:text-lg max-w-xl mb-10 animate-slide-up leading-relaxed" style="animation-delay: 0.2s">
          Lebih dari sekadar perjalanan wisata rohani — kami padukan ibadah umroh & haji dengan ilmu <em>Magnet Rezeki</em> untuk pengalaman spiritual yang benar-benar mengubah hidup Anda.
        </p>

        <!-- CTA Buttons -->
        <div class="flex flex-col sm:flex-row gap-4 animate-slide-up" style="animation-delay: 0.3s">
          <a href="#paket" class="btn-primary text-base">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
            </svg>
            Lihat Paket Kami
          </a>
          <a
            href="https://api.whatsapp.com/send?phone=6282260008541&text=Bismillah, saya ingin konsultasi MR Travel"
            target="_blank"
            class="btn-outline text-base"
          >
            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
              <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
            </svg>
            Konsultasi WhatsApp
          </a>
        </div>

        <!-- Stats Row -->
        <div class="flex flex-wrap gap-8 mt-14 animate-slide-up" style="animation-delay: 0.4s">
          <div v-for="stat in stats" :key="stat.label" class="text-center sm:text-left">
            <div class="font-display text-3xl text-gold-400 font-bold">{{ stat.value }}</div>
            <div class="font-body text-white/50 text-sm mt-0.5">{{ stat.label }}</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="absolute bottom-8 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 text-white/40 animate-bounce">
      <span class="font-body text-xs tracking-widest uppercase">Scroll</span>
      <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M19 9l-7 7-7-7"/>
      </svg>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { value: '1000+', label: 'Jamaah' },
  { value: '5+', label: 'Program' },
  { value: '4+', label: 'Tahun Beroperasi' },
  { value: '125rb+', label: 'Komunitas MR' },
]
</script>
