<template>
  <section class="py-20 bg-white">
    <div class="container mx-auto px-6">
      <div class="text-center mb-14">
        <div class="section-tag justify-center mb-4">
          <span class="w-8 h-px bg-gold-500 inline-block"></span>
          Tim Kami
          <span class="w-8 h-px bg-gold-500 inline-block"></span>
        </div>
        <h2 class="section-title">Dipimpin Orang-Orang Terbaik</h2>
      </div>

      <div class="grid grid-cols-2 md:grid-cols-4 gap-8 max-w-3xl mx-auto">
        <div v-for="(member, i) in team" :key="i" class="text-center group">
          <div class="w-24 h-24 mx-auto rounded-2xl bg-gradient-to-br mb-4 flex items-center justify-center text-3xl shadow-lg group-hover:shadow-xl group-hover:-translate-y-1 transition-all duration-300"
            :class="member.bgClass">
            {{ member.emoji }}
          </div>
          <div class="font-display text-gray-900 font-semibold">{{ member.name }}</div>
          <div class="font-body text-gold-600 text-xs mt-0.5">{{ member.role }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const team = [
  { name: 'Nasrullah', role: 'Pembimbing Utama', emoji: '👨‍🏫', bgClass: 'from-emerald-100 to-emerald-200' },
  { name: 'Agus Susanto', role: 'Direktur Koperasi MR', emoji: '👨‍💼', bgClass: 'from-gold-100 to-gold-200' },
  { name: 'Aang Ahmadtiar', role: 'Manager Haji', emoji: '🕌', bgClass: 'from-sand-100 to-sand-200' },
  { name: 'Reny K. Wardhani', role: 'Manager Umroh', emoji: '👩‍💼', bgClass: 'from-teal-100 to-teal-200' },
]
</script>
