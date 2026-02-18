<template>
  <nav
    :class="[
      'fixed top-0 left-0 right-0 z-50 transition-all duration-500',
      scrolled
        ? 'bg-white/95 backdrop-blur-sm shadow-md py-3'
        : 'bg-transparent py-5'
    ]"
  >
    <div class="container mx-auto px-6 flex items-center justify-between">
      <!-- Logo -->
      <div class="flex items-center">
        <a href="#" class="flex items-center gap-3 group">
        <img src="/images/logomrtmr.png" alt="logo mrt" class="w-full h-12">
        </a>
        <div>
          <div :class="['font-display font-bold text-md leading-none transition-colors',scrolled ? 'text-gold-600' : 'text-gold-400']">Magnet Rezeki</div>
          <div :class="['text-sm transition-colors',scrolled ? 'text-gold-600' : 'text-gold-400']">Travel</div>

        </div>
      </div>
      

      <!-- Desktop Nav -->
      <div class="hidden lg:flex items-center gap-8">
        <div v-for="item in navItems" :key="item.label" class="relative group">
          <button
            :class="['font-body text-sm font-medium transition-colors flex items-center gap-1', scrolled ? 'text-gray-700 hover:text-gold-600' : 'text-white/90 hover:text-gold-300']"
          >
            {{ item.label }}
            <svg v-if="item.children" class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
          <!-- Dropdown -->
          <div v-if="item.children" class="absolute top-full left-1/2 -translate-x-1/2 mt-3 w-52 bg-white rounded-2xl shadow-xl border border-gray-100 opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all duration-200 overflow-hidden">
            <div class="py-2">
              <a
                v-for="child in item.children"
                :key="child.label"
                :href="child.href"
                class="block px-4 py-2.5 text-sm font-body text-gray-700 hover:bg-gold-50 hover:text-gold-700 transition-colors"
              >
                {{ child.label }}
              </a>
            </div>
          </div>
        </div>
      </div>

      <!-- CTA -->
      <div class="hidden lg:flex items-center gap-3">
        <a
          href="https://api.whatsapp.com/send?phone=6282260008541"
          target="_blank"
          class="btn-primary text-sm py-2.5 px-5"
        >
          <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
            <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
          </svg>
          Konsultasi Gratis
        </a>
      </div>

      <!-- Mobile Menu Button -->
      <button
        @click="mobileOpen = !mobileOpen"
        :class="['lg:hidden p-2 rounded-lg transition-colors', scrolled ? 'text-gray-700' : 'text-white']"
      >
        <svg v-if="!mobileOpen" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
        </svg>
        <svg v-else class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
    </div>

    <!-- Mobile Menu -->
    <div
      v-show="mobileOpen"
      class="lg:hidden bg-white/98 backdrop-blur-sm border-t border-gray-100 shadow-xl"
    >
      <div class="container mx-auto px-6 py-4 space-y-1">
        <template v-for="item in navItems" :key="item.label">
          <div class="py-1">
            <div class="font-body font-semibold text-sm text-gold-600 tracking-wide py-2">{{ item.label }}</div>
            <template v-if="item.children">
              <a
                v-for="child in item.children"
                :key="child.label"
                :href="child.href"
                class="block pl-3 py-1.5 text-sm text-gray-600 hover:text-gold-600 transition-colors"
              >
                {{ child.label }}
              </a>
            </template>
          </div>
        </template>
        <div class="pt-3 pb-2">
          <a
            href="https://api.whatsapp.com/send?phone=6282260008541"
            class="btn-primary w-full justify-center text-sm"
          >
            Konsultasi Gratis via WhatsApp
          </a>
        </div>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const scrolled = ref(false)
const mobileOpen = ref(false)

const handleScroll = () => {
  scrolled.value = window.scrollY > 50
}

onMounted(() => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))

const navItems = [
  {
    label: 'Umroh',
    children: [
      { label: 'Super Camp Umroh', href: '#paket' },
      { label: 'Umroh Private Training', href: '#paket' },
      { label: 'Umroh Plus Destinasi', href: '#paket' },
    ]
  },
  {
    label: 'Haji',
    children: [
      { label: 'Haji Khusus', href: '#paket' },
      { label: 'Haji Reguler', href: '#paket' },
    ]
  },
  {
    label: 'Tabungan',
    children: [
      { label: 'Simpanan Umroh', href: '#tabungan' },
      { label: 'Tabungan Haji', href: '#tabungan' },
    ]
  },
  {
    label: 'Trip Dunia',
    children: [
      { label: 'Mesir Aqsha Jordan', href: '#destinasi' },
      { label: 'Turkiye Dream Journey', href: '#destinasi' },
    ]
  },
  { label: 'Tentang Kami', href: '#tentang' },
]
</script>
