<script setup lang="ts">
import { ref, computed } from 'vue'

const business = {
  longitude: 72.9863121,
  latitude: 33.68397,
  title: "Geroz Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Geeros Salon and Spa, F-11 Markaz F 11 Markaz F-11, Islamabad, Pakistan",
  phone: "+92 323 5890600",
  review_count: 725,
  review_rating: 4.4,
  reviews_per_rating: { "1": 45, "2": 23, "3": 31, "4": 95, "5": 531 },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfJlCngayof9kmdesflk7phWdWm25NfBK_9fz67miQWi9xMxrdfo5-xw2sU65gx5XEFlT25Wqt-Z1JOYoXssQsgh6NChw4dXuBSVX6unoUpqBRNoSobti2w7AQFnhm7fZ7_m2Sg=w426-h240-k-no",
  timezone: "Asia/Karachi",
  map_link: "https://www.google.com/maps/place/Geroz+Salon/data=!4m7!3m6!1s0x38df95f8cbdd560d:0x58bf8417b31ed991!8m2!3d33.68397!4d72.9863121!16s%2Fg%2F11crzlxm2p!19sChIJDVbdy_iV3zgRkdkesxeEv1g?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  open_hours: {
    "Monday": ["10 AM–8 PM"],
    "Tuesday": ["10 AM–8 PM"],
    "Wednesday": ["10 AM–8 PM"],
    "Thursday": ["10 AM–8 PM"],
    "Friday": ["10 AM–8 PM"],
    "Saturday": ["10 AM–8 PM"],
    "Sunday": ["10 AM–8 PM"]
  },
  services: [
    { name: "Hair Styling & Botox", desc: "Expert root touch-ups, signature haircuts, blow-drys, and advanced hair botox treatments by professional stylists." },
    { name: "Bridal & Party Makeup", desc: "Exquisite makeup looks tailored for your special occasions, valimas, and festive celebrations." },
    { name: "Relaxing Facials", desc: "Rejuvenating skin treatments and soothing facial massages for a radiant, glowing complexion." },
    { name: "Manicure & Pedicure", desc: "Pampering hand and foot care services designed to refresh and revitalize your nails and skin." }
  ],
  user_reviews: [
    {
      Name: "s j",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKGaICeQiyctDZLx5Pl3qsj4PSX5hT9CGO9iCzJLRsf34MqWQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Came for multiple services few months back and absolutely worth it! Saima was so professional and advised me on my hair color for root touch up and hair botox treatment. The haircut I got from Saima was perfect 💯 and I am so happy with my hair botox treatment. The others were so great too Nauman, Trinza. Esha gave a very relaxing facial and massage.",
      When: "2 weeks ago"
    },
    {
      Name: "Sameen Sheikh",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL7_MLIEv4T-vLyywut2lmVbuyVQlzZKJd2o58NR1nFoK1u2w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "One of the best salons in Islamabad! Emaan and Bubbli are exceptional at hair, and Rani’s makeup is absolutely amazing. The entire team makes you feel right at home, while ensuring every little detail is perfect.",
      When: "a week ago"
    },
    {
      Name: "Aqsa Zia",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJWYav_3lGrgDbEwCGXleWo7U5Xi4oKcVfYbEwy1jzhRapc=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience at Geroz Salon! Saba did my haircut and blow-dry, and the results were fantastic. She did an amazing job, and I absolutely loved how my hair turned out. Highly recommend Saba!",
      When: "a month ago"
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Visit ${business.title} in F-11 Markaz, Islamabad for expert hair styling, makeup, facials, and spa treatments. Rated 4.4/5 by over 700 clients.`,
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: `Professional beauty salon & spa in F-11 Markaz, Islamabad. Book your appointment today.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  key: 'og',
  width: 1200,
  height: 630,
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})

const mobileMenuOpen = ref(false)
const todayName = computed(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  return days[new Date().getDay()]
})
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 font-sans selection:rose-100">
      
      <!-- Top Bar / Announcement -->
      <div class="bg-rose-50 text-rose-900 px-4 py-2 text-xs sm:text-sm font-medium border-b border-rose-100">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-1">
          <div class="flex items-center gap-2">
            <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-600 flex-shrink-0" />
            <span>F-11 Markaz, Islamabad, Pakistan</span>
          </div>
          <div class="flex items-center gap-4">
            <div class="flex items-center gap-1.5">
              <UIcon name="i-lucide-phone" class="w-4 h-4 text-rose-600 flex-shrink-0" />
              <a :href="`tel:${business.phone}`" class="hover:underline font-semibold">{{ business.phone }}</a>
            </div>
            <div class="hidden md:flex items-center gap-1 text-amber-600 font-semibold">
              <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
              <span>{{ business.review_rating }} ({{ business.review_count }}+ reviews)</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Navigation Header -->
      <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-gray-100 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          
          <NuxtLink to="#" class="flex items-center gap-3 group">
            <div class="w-10 h-10 rounded-xl bg-rose-600 flex items-center justify-center text-white shadow-md shadow-rose-600/20 group-hover:scale-105 transition-transform">
              <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
            </div>
            <div>
              <span class="text-xl font-bold tracking-tight text-gray-900 block leading-tight">{{ business.title }}</span>
              <span class="text-xs text-rose-600 font-medium uppercase tracking-wider">{{ business.category }}</span>
            </div>
          </NuxtLink>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-rose-600 transition-colors">About</a>
            <a href="#services" class="hover:text-rose-600 transition-colors">Services</a>
            <a href="#gallery" class="hover:text-rose-600 transition-colors">Gallery</a>
            <a href="#reviews" class="hover:text-rose-600 transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-rose-600 transition-colors">Hours & Location</a>
          </nav>

          <!-- Action Button -->
          <div class="hidden sm:flex items-center gap-3">
            <UButton 
              :to="`tel:${business.phone}`"
              color="rose"
              variant="solid"
              size="lg"
              icon="i-lucide-phone-call"
              class="shadow-sm font-semibold rounded-xl px-5"
            >
              Call to Book
            </UButton>
          </div>

          <!-- Mobile Menu Toggle -->
          <button 
            @click="mobileMenuOpen = !mobileMenuOpen"
            class="md:hidden p-2 rounded-lg text-gray-600 hover:text-gray-900 hover:bg-gray-100 transition-colors"
            aria-label="Toggle menu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>

        <!-- Mobile Menu -->
        <div v-if="mobileMenuOpen" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
          <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-gray-600 font-medium hover:text-rose-600">About</a>
          <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-gray-600 font-medium hover:text-rose-600">Services</a>
          <a @click="mobileMenuOpen = false" href="#gallery" class="block py-2 text-gray-600 font-medium hover:text-rose-600">Gallery</a>
          <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-gray-600 font-medium hover:text-rose-600">Reviews</a>
          <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-gray-600 font-medium hover:text-rose-600">Hours & Location</a>
          <div class="pt-2">
            <UButton 
              :to="`tel:${business.phone}`"
              color="rose"
              block
              size="lg"
              icon="i-lucide-phone-call"
            >
              Call Now: {{ business.phone }}
            </UButton>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-rose-50/60 via-white to-white py-16 lg:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
              
              <!-- Badge -->
              <div class="inline-flex items-center gap-2 bg-white border border-rose-200 px-4 py-2 rounded-full shadow-xs">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                  <span class="ml-1.5 text-xs font-bold text-gray-900">{{ business.review_rating }} / 5.0 Rating</span>
                </div>
                <span class="text-gray-300">•</span>
                <span class="text-xs font-medium text-gray-600">{{ business.review_count }}+ Trusted Reviews</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-gray-900 leading-[1.1]">
                Elevate Your Beauty at <span class="text-rose-600">{{ business.title }}</span>
              </h1>

              <!-- Description -->
              <p class="text-lg sm:text-xl text-gray-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                Experience premier hair styling, professional makeup, rejuvenating facials, and pampering spa treatments delivered by expert stylists in the heart of Islamabad.
              </p>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton 
                  :to="`tel:${business.phone}`"
                  color="rose"
                  size="xl"
                  icon="i-lucide-phone-call"
                  class="w-full sm:w-auto shadow-md shadow-rose-600/20 font-semibold px-8 py-4 rounded-xl"
                >
                  Book Your Appointment
                </UButton>
                <UButton 
                  :to="business.map_link"
                  target="_blank"
                  color="neutral"
                  variant="outline"
                  size="xl"
                  icon="i-lucide-navigation"
                  class="w-full sm:w-auto font-semibold px-8 py-4 rounded-xl"
                >
                  Get Directions
                </UButton>
              </div>

              <!-- Highlights Bar -->
              <div class="pt-6 border-t border-gray-100 grid grid-cols-3 gap-4 text-center lg:text-left">
                <div>
                  <div class="text-2xl font-bold text-gray-900">700+</div>
                  <div class="text-xs text-gray-500 font-medium">Happy Clients</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-gray-900">Expert</div>
                  <div class="text-xs text-gray-500 font-medium">Stylists Team</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-gray-900">F-11</div>
                  <div class="text-xs text-gray-500 font-medium">Prime Location</div>
                </div>
              </div>

            </div>

            <!-- Hero Image / Thumbnail Card -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Decorative background glow -->
                <div class="absolute -inset-4 bg-gradient-to-r from-rose-200 to-pink-200 rounded-3xl blur-2xl opacity-50 -z-10 animate-pulse"></div>
                
                <div class="bg-white p-3 rounded-3xl shadow-xl border border-gray-100">
                  <div class="relative overflow-hidden rounded-2xl aspect-[4/3] bg-gray-100">
                    <img 
                      :src="business.thumbnail" 
                      :alt="business.title"
                      class="w-full h-full object-cover hover:scale-105 transition-transform duration-700"
                    />
                    <div class="absolute inset-0 bg-gradient-to-t from-black/50 via-transparent to-transparent flex items-end p-6">
                      <div class="text-white">
                        <span class="bg-rose-600 text-white text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full mb-2 inline-block">
                          {{ business.category }}
                        </span>
                        <h2 class="text-xl font-bold">Geeros Salon and Spa</h2>
                        <p class="text-xs text-gray-200 mt-0.5">F-11 Markaz, Islamabad</p>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Trust & Highlights Section -->
      <section class="py-12 bg-gray-50 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
            
            <div class="bg-white p-6 rounded-2xl border border-gray-100 shadow-xs flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center flex-shrink-0">
                <UIcon name="i-lucide-star" class="w-6 h-6 fill-current" />
              </div>
              <div>
                <div class="text-lg font-bold text-gray-900">{{ business.review_rating }} / 5.0</div>
                <div class="text-xs text-gray-500 font-medium">Google Rating ({{ business.review_count }} reviews)</div>
              </div>
            </div>

            <div class="bg-white p-6 rounded-2xl border border-gray-100 shadow-xs flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center flex-shrink-0">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <div>
                <div class="text-lg font-bold text-gray-900">Open Daily</div>
                <div class="text-xs text-gray-500 font-medium">10:00 AM – 8:00 PM</div>
              </div>
            </div>

            <div class="bg-white p-6 rounded-2xl border border-gray-100 shadow-xs flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-purple-50 text-purple-600 flex items-center justify-center flex-shrink-0">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
              </div>
              <div>
                <div class="text-lg font-bold text-gray-900">F-11 Markaz</div>
                <div class="text-xs text-gray-500 font-medium">Islamabad, Pakistan</div>
              </div>
            </div>

            <div class="bg-white p-6 rounded-2xl border border-gray-100 shadow-xs flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center flex-shrink-0">
                <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
              </div>
              <div>
                <div class="text-lg font-bold text-gray-900">Professional</div>
                <div class="text-xs text-gray-500 font-medium">Trusted Beauty Team</div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            
            <div class="lg:col-span-6 relative">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl border border-gray-100 aspect-[4/3] bg-gray-100">
                <img 
                  :src="business.thumbnail" 
                  alt="Geroz Salon interior"
                  class="w-full h-full object-cover"
                  loading="lazy"
                />
              </div>
              <div class="absolute -bottom-6 -right-6 bg-white p-6 rounded-2xl shadow-xl border border-gray-100 hidden sm:block max-w-xs">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center font-bold">
                    ✓
                  </div>
                  <div>
                    <div class="text-sm font-bold text-gray-900">Client Favorite</div>
                    <div class="text-xs text-gray-500">Over 500 five-star reviews on Google</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 bg-rose-50 text-rose-700 px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wider">
                About Our Salon
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
                Your Trusted Destination for Luxury Beauty & Care in Islamabad
              </h2>

              <p class="text-lg text-gray-600 leading-relaxed">
                Located conveniently in F-11 Markaz, <span class="font-semibold text-gray-900">Geroz Salon</span> (Geeros Salon and Spa) is dedicated to providing top-tier beauty and wellness services. Whether you are looking for a complete hair makeover, root touch-up, hair botox treatment, flawless party makeup, or a relaxing facial and manicure-pedicure, our professional team ensures you feel pampered and valued.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Professional & Experienced Stylists</h3>
                    <p class="text-sm text-gray-500">Skilled experts dedicated to personalized hair and beauty consultations.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Relaxing & Welcoming Atmosphere</h3>
                    <p class="text-sm text-gray-500">Designed to give you a tranquil escape from your busy schedule.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Premium Treatments</h3>
                    <p class="text-sm text-gray-500">Specialized hair botox, rejuvenating facials, and complete nail care.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton 
                  :to="`tel:${business.phone}`"
                  color="rose"
                  variant="solid"
                  size="lg"
                  icon="i-lucide-phone-call"
                  class="font-semibold rounded-xl"
                >
                  Contact Us Today
                </UButton>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-rose-600 text-xs font-bold uppercase tracking-wider bg-rose-50 px-3 py-1 rounded-full">
              Our Offerings
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              Signature Beauty & Spa Services
            </h2>
            <p class="text-lg text-gray-600">
              Discover our range of professional treatments tailored to enhance your natural beauty.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="(service, idx) in business.services" 
              :key="idx"
              class="bg-white p-8 rounded-2xl border border-gray-100 shadow-xs hover:shadow-xl transition-all duration-300 flex flex-col justify-between group"
            >
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center group-hover:bg-rose-600 group-hover:text-white transition-colors duration-300">
                  <UIcon 
                    :name="idx === 0 ? 'i-lucide-scissors' : idx === 1 ? 'i-lucide-sparkles' : idx === 2 ? 'i-lucide-heart' : 'i-lucide-hand-metal'" 
                    class="w-6 h-6" 
                  />
                </div>
                <h3 class="text-xl font-bold text-gray-900">{{ service.name }}</h3>
                <p class="text-sm text-gray-600 leading-relaxed">{{ service.desc }}</p>
              </div>

              <div class="pt-6 mt-6 border-t border-gray-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-rose-600 uppercase tracking-wider">Book Now</span>
                <a :href="`tel:${business.phone}`" class="w-8 h-8 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center hover:bg-rose-600 hover:text-white transition-colors">
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Customer Reviews / Testimonials -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4 max-w-2xl">
              <span class="text-rose-600 text-xs font-bold uppercase tracking-wider bg-rose-50 px-3 py-1 rounded-full">
                Testimonials
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
                What Our Clients Say
              </h2>
              <p class="text-lg text-gray-600">
                Read authentic Google reviews from our valued clients in Islamabad.
              </p>
            </div>

            <!-- Rating overview badge -->
            <div class="bg-gray-50 p-4 rounded-2xl border border-gray-100 flex items-center gap-4 flex-shrink-0">
              <div class="text-3xl font-extrabold text-gray-900">{{ business.review_rating }}</div>
              <div>
                <div class="flex text-amber-500 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <div class="text-xs text-gray-500 font-medium">Based on {{ business.review_count }} Google reviews</div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div 
              v-for="(review, idx) in business.user_reviews" 
              :key="idx"
              class="bg-gray-50 p-8 rounded-2xl border border-gray-100 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-gray-400 font-medium">{{ review.When }}</span>
                </div>

                <p class="text-gray-700 text-sm leading-relaxed italic">
                  "{{ review.Description }}"
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-gray-200 flex items-center gap-3">
                <img 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  class="w-10 h-10 rounded-full object-cover border border-white shadow-xs"
                  loading="lazy"
                />
                <div>
                  <div class="font-bold text-gray-900 text-sm">{{ review.Name }}</div>
                  <div class="text-xs text-rose-600 font-medium">Verified Google Reviewer</div>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Opening Hours -->
            <div class="lg:col-span-6 bg-white p-8 sm:p-10 rounded-3xl border border-gray-100 shadow-xs flex flex-col justify-between">
              <div class="space-y-6">
                <div>
                  <span class="text-rose-600 text-xs font-bold uppercase tracking-wider bg-rose-50 px-3 py-1 rounded-full">
                    Schedule
                  </span>
                  <h2 class="text-2xl sm:text-3xl font-extrabold text-gray-900 tracking-tight mt-3">
                    Opening Hours
                  </h2>
                  <p class="text-sm text-gray-500 mt-1">We are open 7 days a week to serve you.</p>
                </div>

                <div class="divide-y divide-gray-100">
                  <div 
                    v-for="(hours, day) in business.open_hours" 
                    :key="day" 
                    class="py-3.5 flex items-center justify-between text-sm"
                    :class="{ 'font-bold text-rose-600': day === todayName }"
                  >
                    <span class="flex items-center gap-2">
                      <span class="w-2 h-2 rounded-full" :class="day === todayName ? 'bg-rose-600 animate-pulse' : 'bg-gray-300'"></span>
                      {{ day }}
                    </span>
                    <span class="font-medium text-gray-900">{{ hours[0] }}</span>
                  </div>
                </div>
              </div>

              <div class="pt-8 mt-8 border-t border-gray-100">
                <UButton 
                  :to="`tel:${business.phone}`"
                  color="rose"
                  block
                  size="lg"
                  icon="i-lucide-calendar"
                  class="font-semibold rounded-xl"
                >
                  Book Appointment Now
                </UButton>
              </div>
            </div>

            <!-- Location & Contact -->
            <div class="lg:col-span-6 bg-white p-8 sm:p-10 rounded-3xl border border-gray-100 shadow-xs flex flex-col justify-between">
              <div class="space-y-6">
                <div>
                  <span class="text-rose-600 text-xs font-bold uppercase tracking-wider bg-rose-50 px-3 py-1 rounded-full">
                    Find Us
                  </span>
                  <h2 class="text-2xl sm:text-3xl font-extrabold text-gray-900 tracking-tight mt-3">
                    Visit Our Salon
                  </h2>
                  <p class="text-sm text-gray-500 mt-1">Easily accessible in F-11 Markaz, Islamabad.</p>
                </div>

                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center flex-shrink-0">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <div>
                      <div class="text-xs text-gray-400 font-semibold uppercase">Address</div>
                      <div class="text-gray-900 font-medium text-sm mt-0.5">{{ business.address }}</div>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center flex-shrink-0">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <div class="text-xs text-gray-400 font-semibold uppercase">Phone Number</div>
                      <a :href="`tel:${business.phone}`" class="text-rose-600 font-bold text-sm mt-0.5 hover:underline block">{{ business.phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center flex-shrink-0">
                      <UIcon name="i-lucide-globe" class="w-5 h-5" />
                    </div>
                    <div>
                      <div class="text-xs text-gray-400 font-semibold uppercase">Google Maps</div>
                      <a :href="business.map_link" target="_blank" class="text-rose-600 font-semibold text-sm mt-0.5 hover:underline inline-flex items-center gap-1">
                        View location on Google Maps <UIcon name="i-lucide-external-link" class="w-3.5 h-3.5" />
                      </a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-8 mt-8 border-t border-gray-100">
                <UButton 
                  :to="business.map_link"
                  target="_blank"
                  color="neutral"
                  variant="outline"
                  block
                  size="lg"
                  icon="i-lucide-navigation"
                  class="font-semibold rounded-xl"
                >
                  Get Directions
                </UButton>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- CTA Footer Banner -->
      <section class="py-16 bg-rose-600 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready for Your Next Transformation?
          </h2>
          <p class="text-rose-100 max-w-xl mx-auto text-lg">
            Experience expert styling and luxurious pampering at {{ business.title }}. Call us today to book your session.
          </p>
          <div class="pt-2">
            <UButton 
              :to="`tel:${business.phone}`"
              color="white"
              size="xl"
              icon="i-lucide-phone-call"
              class="font-bold px-8 py-4 rounded-xl text-rose-600 hover:bg-rose-50"
            >
              Call {{ business.phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-gray-900 text-gray-400 py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-gray-800">
            
            <div class="md:col-span-5 space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-rose-600 flex items-center justify-center text-white">
                  <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
                </div>
                <span class="text-xl font-bold tracking-tight text-white">{{ business.title }}</span>
              </div>
              <p class="text-sm text-gray-400 leading-relaxed max-w-sm">
                Premier beauty salon and spa located in F-11 Markaz, Islamabad. Dedicated to exceptional hair styling, makeup, facials, and personal care.
              </p>
              <div class="text-xs text-gray-500">
                Managed by {{ business.owner.name }}
              </div>
            </div>

            <div class="md:col-span-3 space-y-4">
              <h3 class="text-sm font-bold text-white uppercase tracking-wider">Quick Links</h3>
              <ul class="space-y-2.5 text-sm">
                <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
                <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
                <li><a href="#hours" class="hover:text-white transition-colors">Hours & Location</a></li>
              </ul>
            </div>

            <div class="md:col-span-4 space-y-4">
              <h3 class="text-sm font-bold text-white uppercase tracking-wider">Contact Info</h3>
              <ul class="space-y-3 text-sm">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-rose-500 flex-shrink-0 mt-0.5" />
                  <span>{{ business.address }}</span>
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-rose-500 flex-shrink-0" />
                  <a :href="`tel:${business.phone}`" class="hover:text-white transition-colors font-medium">{{ business.phone }}</a>
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-clock" class="w-5 h-5 text-rose-500 flex-shrink-0" />
                  <span>Open Daily: 10 AM–8 PM</span>
                </li>
              </ul>
            </div>

          </div>

          <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
            <div>
              &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
            </div>
            <div class="flex items-center gap-6">
              <a :href="business.map_link" target="_blank" class="hover:text-gray-400">Google Maps Profile</a>
              <a :href="business.owner.link" target="_blank" class="hover:text-gray-400">Owner Contributions</a>
            </div>
          </div>

        </div>
      </footer>

    </div>
  </UApp>
</template>
