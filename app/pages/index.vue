<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: b } = await useFetch('/api/info.json', { default: () => null })

definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Salon'} | Beauty Salon in ${b.value?.complete_address?.city || 'Islamabad'}`,
  description: `Visit ${b.value?.title || 'Geroz Salon'} in ${b.value?.complete_address?.city || 'Islamabad'} for professional beauty services. Rated ${b.value?.review_rating || 4.4}/5 stars by our clients.`,
  ogTitle: b.value?.title,
  ogDescription: b.value?.description || 'Professional beauty salon services in Islamabad.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: b.value?.title,
  twitterDescription: b.value?.description
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

const sections = [
  { name: 'About', id: '#about' },
  { name: 'Reviews', id: '#reviews' },
  { name: 'Hours', id: '#hours' },
  { name: 'Contact', id: '#contact' }
]

const formatHours = (hours: string[]) => hours?.join(', ') || 'Closed'
const today = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const submitForm = () => {
  if (contactForm.value.website) return
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@gerozsalon.com'}?subject=${encodeURIComponent('Enquiry via website')}&body=${encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage: ${contactForm.value.message}`)}`
  window.location.href = mailto
}
</script>

<template>
  <div class="min-h-screen bg-white" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    <nav class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold text-gray-900">{{ b?.title }}</a>
        <div class="hidden md:flex gap-6">
          <a v-for="s in sections" :key="s.id" :href="s.id" class="text-sm font-medium text-gray-600 hover:text-(--brand)">{{ s.name }}</a>
        </div>
        <UButton :to="`tel:${b?.phone}`" label="Call Now" class="bg-(--brand) hover:bg-(--brand-dark)" />
      </div>
    </nav>

    <header id="top" class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <h1 class="text-5xl font-extrabold text-gray-900 mb-6">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Professional beauty services in the heart of Islamabad. Experience premium care and expert styling.</p>
        <div class="flex gap-4 justify-center">
          <UButton label="Book Appointment" :to="`tel:${b?.phone}`" size="lg" />
          <UButton label="Get Directions" :to="`https://www.google.com/maps/search/?api=1&query=${b?.latitude},${b?.longitude}`" variant="soft" size="lg" />
        </div>
      </div>
    </header>

    <main class="max-w-7xl mx-auto px-4 py-16">
      <section id="about" class="grid md:grid-cols-2 gap-12 items-center mb-24">
        <div>
          <h2 class="text-3xl font-bold mb-6">Experience Excellence</h2>
          <p class="text-gray-600 mb-4">Geroz Salon is dedicated to providing high-quality beauty, hair, and spa services. Our team of expert stylists and aestheticians ensures every visit is tailored to your unique needs, leaving you feeling refreshed and confident.</p>
          <UBadge :label="`Rating: ${b?.review_rating} ⭐`" color="neutral" />
        </div>
        <img :src="b?.thumbnail" alt="Salon Preview" class="rounded-2xl shadow-lg w-full h-80 object-cover" referrerpolicy="no-referrer" />
      </section>

      <section id="reviews" class="mb-24">
        <h2 class="text-3xl font-bold mb-10">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 gap-6">
          <div v-for="r in b?.user_reviews?.slice(0, 4)" :key="r.review_id" class="p-6 bg-gray-50 rounded-xl">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="r.ProfilePicture" :alt="r.Name" />
              <div>
                <p class="font-semibold">{{ r.Name }}</p>
                <p class="text-sm text-gray-500">{{ r.Rating }} stars</p>
              </div>
            </div>
            <p class="text-gray-600 text-sm line-clamp-4">{{ r.Description }}</p>
          </div>
        </div>
      </section>

      <section id="hours" class="grid md:grid-cols-2 gap-12 bg-(--brand-soft) p-10 rounded-2xl mb-24">
        <div>
          <h2 class="text-3xl font-bold mb-6">Opening Hours</h2>
          <div class="space-y-2">
            <div v-for="(hours, day) in b?.open_hours" :key="day" class="flex justify-between py-2 border-b border-gray-200" :class="{ 'font-bold text-(--brand)': day === today }">
              <span>{{ day }}</span>
              <span>{{ formatHours(hours) }}</span>
            </div>
          </div>
        </div>
        <div class="flex flex-col justify-center">
          <h3 class="text-xl font-bold mb-4">Location</h3>
          <p class="text-gray-600 mb-4">{{ b?.complete_address?.street }}, {{ b?.complete_address?.borough }}, {{ b?.complete_address?.city }}</p>
          <UButton label="View on Maps" :to="b?.link" variant="outline" target="_blank" />
        </div>
      </section>

      <section id="contact" class="grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
          <p class="text-gray-600 mb-8">Have questions or want to book an appointment? Reach out to us directly or use the form.</p>
          <div class="space-y-4">
            <p><UIcon name="i-lucide-phone" class="mr-2" /> {{ b?.phone }}</p>
            <p><UIcon name="i-lucide-map-pin" class="mr-2" /> {{ b?.complete_address?.city }}</p>
          </div>
        </div>
        <form @submit.prevent="submitForm" class="bg-white p-8 border border-gray-200 rounded-xl shadow-sm">
          <div class="space-y-4">
            <input v-model="contactForm.name" type="text" placeholder="Name" required class="w-full p-3 border rounded-md" />
            <input v-model="contactForm.email" type="email" placeholder="Email" required class="w-full p-3 border rounded-md" />
            <textarea v-model="contactForm.message" placeholder="Message" required class="w-full p-3 border rounded-md h-32"></textarea>
            <input v-model="contactForm.website" type="text" class="hidden" tabindex="-1" aria-hidden="true" />
            <UButton type="submit" label="Open Email to Send" class="w-full justify-center" size="lg" />
          </div>
        </form>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="text-white font-bold mb-4">{{ b?.title }}</p>
        <p class="text-sm">© {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" label="Call" icon="i-lucide-phone" class="flex-1 justify-center" />
      <UButton :to="`https://www.google.com/maps/search/?api=1&query=${b?.latitude},${b?.longitude}`" label="Directions" icon="i-lucide-map-pin" class="flex-1 justify-center" variant="soft" />
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
