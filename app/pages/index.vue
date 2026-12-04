<script setup lang="ts">
/**
 * Geroz Salon - Official Landing Page
 * Created with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light',
});

const business = {
  title: "Geroz Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Geeros Salon and Spa, F-11 Markaz F 11 Markaz F-11, Islamabad, Pakistan",
  complete_address: {
    borough: "F-11 Markaz",
    street: "Geeros Salon and Spa",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  phone: "+92 323 5890600",
  review_count: 725,
  review_rating: 4.4,
  reviews_per_rating: {
    "1": 45,
    "2": 23,
    "3": 31,
    "4": 95,
    "5": 531
  },
  latitude: 33.68397,
  longitude: 72.9863121,
  timezone: "Asia/Karachi",
  open_hours: {
    "Monday": ["10 AM–8 PM"],
    "Tuesday": ["10 AM–8 PM"],
    "Wednesday": ["10 AM–8 PM"],
    "Thursday": ["10 AM–8 PM"],
    "Friday": ["10 AM–8 PM"],
    "Saturday": ["10 AM–8 PM"],
    "Sunday": ["10 AM–8 PM"]
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfJlCngayof9kmdesflk7phWdWm25NfBK_9fz67miQWi9xMxrdfo5-xw2sU65gx5XEFlT25Wqt-Z1JOYoXssQsgh6NChw4dXuBSVX6unoUpqBRNoSobti2w7AQFnhm7fZ7_m2Sg=w1200-k-no",
  user_reviews: [
    {
      Name: "s j",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKGaICeQiyctDZLx5Pl3qsj4PSX5hT9CGO9iCzJLRsf34MqWQ=s120-c-rp-mo-br100",
      Rating: 5,
      text_original: "Came for multiple services few months back and absolutely worth it! Saima was so professional and advised me on my hair color for root touch up and hair botox treatment. The haircut I got from Saima was perfect 💯 and I am so happy with my hair botox treatment.\n\nThe others were so great too Nauman, Trinza. Esha gave a very relaxing facial and massage. The two girls on Mani pedi were great. Geroz will always be my trusted choice :)",
      published_at: "2026-11-18T18:37:23.650345Z"
    },
    {
      Name: "Sameen Sheikh",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL7_MLIEv4T-vLyywut2lmVbuyVQlzZKJd2o58NR1nFoK1u2w=s120-c-rp-mo-br100",
      Rating: 5,
      text_original: "One of the best salons in Islamabad! Emaan and Bubbli are exceptional at hair, and Rani’s makeup is absolutely amazing. The entire team makes you feel right at home, while ensuring every little detail is perfect. Their warmth, professionalism, and talent make every visit such a wonderful experience. Highly recommend! ❤️",
      published_at: "2026-11-21T11:47:36.50825Z"
    },
    {
      Name: "Aqsa Zia",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJWYav_3lGrgDbEwCGXleWo7U5Xi4oKcVfYbEwy1jzhRapc=s120-c-rp-mo-br100",
      Rating: 5,
      text_original: "I had a wonderful experience at Geroz Salon! Saba did my haircut and blow-dry, and the results were fantastic. She did an amazing job, and I absolutely loved how my hair turned out. Highly recommend Saba if you want a beautiful haircut and a perfect blow-dry. Will definitely visit again 💖",
      published_at: "2026-10-10T12:34:18.968728Z"
    }
  ],
  place_id: "ChIJDVbdy_iV3zgRkdkesxeEv1g",
  link: "https://www.google.com/maps/place/Geroz+Salon/data=!4m7!3m6!1s0x38df95f8cbdd560d:0x58bf8417b31ed991!8m2!3d33.68397!4d72.9863121!16s%2Fg%2F11crzlxm2p!19sChIJDVbdy_iV3zgRkdkesxeEv1g"
};

// --- Logic & Helpers ---

const isMenuOpen = ref(false);
const todayName = ref<string | null>(null);
const imageError = ref(false);

onMounted(() => {
  try {
    todayName.value = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: business.timezone 
    }).format(new Date());
  } catch (e) {
    todayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date());
  }

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false;
  });
});

const formattedAddress = computed(() => {
  const { borough, city, country } = business.complete_address;
  return `${borough}, ${city}, ${country}`.replace(/\|/g, '').trim();
});

const phoneLink = computed(() => `tel:${business.phone.replace(/\D/g, '')}`);
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`);

const ratingStats = computed(() => {
  const total = business.review_count;
  const distribution = Object.entries(business.reviews_per_rating).map(([star, count]) => ({
    star: parseInt(star),
    count,
    percentage: (count / total) * 100
  })).reverse();
  return distribution;
});

const formatDate = (isoString: string) => {
  const date = new Date(isoString);
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(date);
};

// --- SEO ---

useSeoMeta({
  title: `${business.title} | Premium ${business.category} in ${business.complete_address.city}`,
  description: `Experience exceptional hair, makeup, and spa services at ${business.title} in ${business.complete_address.borough}, ${business.complete_address.city}. High-rated professionals for haircuts, color, and bridal makeup.`,
  ogTitle: `${business.title} - ${business.category} Islamabad`,
  ogDescription: `Trusted beauty and hair care in F-11 Markaz. Join over ${business.review_count} happy clients at ${business.title}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
});

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
});

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.address,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.borough,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
]);

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 });
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 });

// --- Theme Config ---
const brandStyles = {
  '--brand': '#be185d', // pink-700
  '--brand-dark': '#9d174d', // pink-800
  '--brand-soft': '#fdf2f8', // pink-50
  '--brand-ink': '#831843', // pink-900
};
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh font-sans text-gray-900 bg-white selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-sm">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-gray-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between">
        <a href="#" class="text-xl sm:text-2xl font-serif font-bold tracking-tight text-gray-900">
          {{ business.title }}
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <a :href="phoneLink" class="inline-flex items-center justify-center px-5 py-2.5 bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-semibold rounded-sm transition-all shadow-sm focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) outline-hidden">
            Book Now
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-gray-600 hover:text-gray-900 focus:outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-gray-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a href="#about" @click="isMenuOpen = false" class="text-lg font-medium px-4 py-2 hover:bg-gray-50 rounded-sm">About</a>
          <a href="#services" @click="isMenuOpen = false" class="text-lg font-medium px-4 py-2 hover:bg-gray-50 rounded-sm">Services</a>
          <a href="#reviews" @click="isMenuOpen = false" class="text-lg font-medium px-4 py-2 hover:bg-gray-50 rounded-sm">Reviews</a>
          <a href="#contact" @click="isMenuOpen = false" class="text-lg font-medium px-4 py-2 hover:bg-gray-50 rounded-sm">Contact</a>
          <a :href="phoneLink" class="w-full inline-flex items-center justify-center px-6 py-4 bg-(--brand) text-white font-bold rounded-sm shadow-sm mt-2">
            Call to Book
          </a>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 max-w-2xl">
            <UBadge variant="subtle" class="mb-6 bg-(--brand-soft) text-(--brand-ink) border-none px-3 py-1 text-sm font-semibold rounded-full uppercase tracking-wider">
              {{ business.category }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-serif font-bold text-gray-900 leading-[1.1] mb-6">
              {{ business.title }}
            </h1>
            <p class="text-lg md:text-xl text-gray-600 mb-10 leading-relaxed max-w-lg">
              Premium hair and beauty services in the heart of {{ business.complete_address.borough }}. Experience expert styling, rejuvenating treatments, and professional makeup.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4 mb-10">
              <a :href="phoneLink" class="inline-flex items-center justify-center px-8 py-4 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-sm transition-all shadow-md hover:shadow-lg focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) group">
                <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                Book Your Appointment
              </a>
              <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-8 py-4 bg-white border border-gray-200 hover:border-gray-300 text-gray-700 font-bold rounded-sm transition-all shadow-xs">
                Get Directions
              </a>
            </div>

            <div v-if="business.review_count > 0" class="flex items-center gap-4 text-sm font-medium text-gray-500">
              <div class="flex gap-0.5 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span>{{ business.review_rating }} stars &middot; {{ business.review_count }} verified reviews</span>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute -inset-4 bg-(--brand-soft) rounded-2xl rotate-2 transition-transform group-hover:rotate-1 motion-reduce:transition-none"></div>
            <div class="relative aspect-4/3 rounded-xl overflow-hidden shadow-2xl border-4 border-white bg-gray-100">
              <img 
                v-if="!imageError"
                :src="business.thumbnail" 
                :alt="`${business.title} – Professional Interior`"
                width="1200"
                height="900"
                class="w-full h-full object-cover"
                fetchpriority="high"
                loading="eager"
                referrerpolicy="no-referrer"
                @error="imageError = true"
              />
              <div v-else class="w-full h-full flex items-center justify-center bg-gray-50 text-(--brand-ink)">
                <UIcon name="i-lucide-sparkles" class="size-16 opacity-20" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Info Bar -->
      <section class="bg-gray-50 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 py-8 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-full bg-white flex items-center justify-center shadow-xs border border-gray-100 text-(--brand-ink)">
              <UIcon name="i-lucide-map-pin" class="size-6" />
            </div>
            <div>
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest">Location</p>
              <p class="text-sm font-semibold text-gray-900">{{ business.complete_address.borough }}</p>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-full bg-white flex items-center justify-center shadow-xs border border-gray-100 text-(--brand-ink)">
              <UIcon name="i-lucide-clock" class="size-6" />
            </div>
            <div>
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest">Today</p>
              <p class="text-sm font-semibold text-gray-900" v-if="todayName">
                {{ business.open_hours[todayName as keyof typeof business.open_hours]?.[0] || '10 AM – 8 PM' }}
              </p>
              <p class="text-sm font-semibold text-gray-900" v-else>Open Daily</p>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-full bg-white flex items-center justify-center shadow-xs border border-gray-100 text-(--brand-ink)">
              <UIcon name="i-lucide-phone" class="size-6" />
            </div>
            <div>
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest">Call Us</p>
              <p class="text-sm font-semibold text-gray-900">{{ business.phone }}</p>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-full bg-white flex items-center justify-center shadow-xs border border-gray-100 text-(--brand-ink)">
              <UIcon name="i-lucide-star" class="size-6" />
            </div>
            <div>
              <p class="text-xs font-bold text-gray-400 uppercase tracking-widest">Reviews</p>
              <p class="text-sm font-semibold text-gray-900">{{ business.review_rating }} Rating</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-16 items-center">
          <div class="order-2 lg:order-1">
            <h2 class="text-4xl font-serif font-bold text-gray-900 mb-8">Expert Beauty & Care in Islamabad</h2>
            <div class="space-y-6 text-lg text-gray-600 leading-relaxed">
              <p>
                Located in F-11 Markaz, {{ business.title }} is a premier destination for those seeking professional beauty and hair services. Our team is dedicated to providing a welcoming atmosphere and ensuring every detail of your visit is perfect.
              </p>
              <p>
                Reviewers frequently highlight our hair treatments, including root touch-ups, hair botox, and precision haircuts. We pride ourselves on the professionalism and talent of our stylists, who strive to make every client feel at home.
              </p>
              <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <li v-for="feature in ['Professional Hair Botox', 'Expert Hair Color', 'Bridal & Party Makeup', 'Relaxing Facials']" :key="feature" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-emerald-600 shrink-0" />
                  <span class="text-sm font-semibold text-gray-700">{{ feature }}</span>
                </li>
              </ul>
            </div>
          </div>
          <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
            <div class="space-y-4 pt-12">
              <div class="aspect-square bg-(--brand-soft) rounded-lg flex items-center justify-center overflow-hidden border border-gray-100">
                <UIcon name="i-lucide-scissors" class="size-12 text-(--brand-ink) opacity-40" />
              </div>
              <div class="aspect-4/5 bg-gray-100 rounded-lg overflow-hidden shadow-sm">
                <img :src="business.thumbnail" alt="Detail" class="w-full h-full object-cover grayscale opacity-50" loading="lazy" width="400" height="500" />
              </div>
            </div>
            <div class="space-y-4">
              <div class="aspect-4/5 bg-gray-50 border border-gray-100 rounded-lg p-6 flex flex-col justify-end">
                <p class="text-3xl font-serif font-bold text-(--brand-ink)">{{ business.review_count }}+</p>
                <p class="text-sm font-bold text-gray-400 uppercase tracking-widest">Happy Clients</p>
              </div>
              <div class="aspect-square bg-white border border-gray-100 rounded-lg flex items-center justify-center p-8 text-center">
                <p class="text-sm font-medium italic text-gray-500">"The whole team was so nice and make you feel welcome."</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-4xl font-serif font-bold text-gray-900 mb-4">Our Services</h2>
            <p class="text-gray-600">Explore our wide range of professional treatments tailored to your unique beauty needs.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in [
              { title: 'Hair Design', items: ['Signature Haircuts', 'Hair Botox Treatment', 'Root Touch-ups', 'Professional Blow-dry'], icon: 'i-lucide-scissors' },
              { title: 'Beauty & Makeup', items: ['Bridal Makeup', 'Mehndi & Valima Looks', 'Party Makeup', 'Professional Styling'], icon: 'i-lucide-palette' },
              { title: 'Spa & Wellness', items: ['Relaxing Facials', 'Body Massage', 'Premium Mani-Pedi', 'Hand & Foot Care'], icon: 'i-lucide-heart' }
            ]" :key="service.title" class="bg-white p-8 rounded-xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
              <div class="size-14 rounded-lg bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) mb-6">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h3 class="text-2xl font-serif font-bold text-gray-900 mb-6">{{ service.title }}</h3>
              <ul class="space-y-4">
                <li v-for="item in service.items" :key="item" class="flex items-center gap-3 text-gray-600">
                  <div class="size-1.5 rounded-full bg-(--brand)"></div>
                  <span class="font-medium">{{ item }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="flex flex-col lg:flex-row gap-16">
            <!-- Sidebar: Rating Summary -->
            <div class="lg:w-1/3">
              <h2 class="text-4xl font-serif font-bold text-gray-900 mb-6">Client Love</h2>
              <p class="text-gray-600 mb-8">Read what our clients say about their experience at {{ business.title }}. We value every piece of feedback.</p>
              
              <div class="bg-gray-50 p-8 rounded-xl border border-gray-100">
                <div class="flex items-end gap-3 mb-6">
                  <p class="text-5xl font-bold text-gray-900 leading-none">{{ business.review_rating }}</p>
                  <div class="pb-1">
                    <div class="flex gap-0.5 text-amber-400 mb-1">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                    </div>
                    <p class="text-sm font-bold text-gray-500 uppercase tracking-widest">Average Score</p>
                  </div>
                </div>

                <div class="space-y-3">
                  <div v-for="stat in ratingStats" :key="stat.star" class="flex items-center gap-4">
                    <span class="text-xs font-bold text-gray-500 w-3">{{ stat.star }}</span>
                    <div class="flex-1 h-2 bg-gray-200 rounded-full overflow-hidden">
                      <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${stat.percentage}%` }"></div>
                    </div>
                    <span class="text-xs font-medium text-gray-400 w-8 text-right">{{ Math.round(stat.percentage) }}%</span>
                  </div>
                </div>
                <p class="text-center text-xs font-bold text-gray-400 mt-8 uppercase tracking-widest">Based on {{ business.review_count }} Reviews</p>
              </div>
            </div>

            <!-- Review Cards -->
            <div class="lg:w-2/3 grid sm:grid-cols-2 gap-6">
              <div v-for="review in business.user_reviews" :key="review.Name" class="bg-white p-6 rounded-xl border border-gray-100 shadow-xs hover:border-(--brand-soft) transition-colors flex flex-col h-full">
                <div class="flex items-center gap-3 mb-4">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" class="size-10" />
                  <div>
                    <p class="text-sm font-bold text-gray-900">{{ review.Name }}</p>
                    <p class="text-xs text-gray-400">{{ formatDate(review.published_at) }}</p>
                  </div>
                </div>
                <div class="flex gap-0.5 text-amber-400 mb-4">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
                </div>
                <p class="text-gray-600 text-sm leading-relaxed whitespace-pre-line line-clamp-6 italic">
                  "{{ review.text_original }}"
                </p>
              </div>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-(--brand-ink) font-bold hover:underline">
              Read all {{ business.review_count }} reviews on Google
              <UIcon name="i-lucide-arrow-right" class="ml-2 size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Hours & Map -->
      <section id="contact" class="py-24 bg-gray-50 border-y border-gray-100 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-16">
          <!-- Hours -->
          <div>
            <h2 class="text-4xl font-serif font-bold text-gray-900 mb-8">Visit Us</h2>
            <div class="bg-white p-8 rounded-xl border border-gray-100 shadow-sm">
              <h3 class="text-xl font-bold mb-6 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="text-(--brand-ink)" />
                Opening Hours
              </h3>
              <div class="space-y-4">
                <div 
                  v-for="(ranges, day) in business.open_hours" 
                  :key="day" 
                  class="flex justify-between items-center py-2 border-b border-gray-50 last:border-0"
                  :class="{ 'text-(--brand-ink) font-bold': day === todayName }"
                >
                  <span class="text-sm font-semibold uppercase tracking-wider text-gray-500" :class="{ 'text-(--brand-ink)': day === todayName }">{{ day }}</span>
                  <span class="text-sm font-bold text-gray-900">{{ ranges[0] }}</span>
                </div>
              </div>
            </div>

            <div class="mt-8 space-y-6">
              <div class="flex items-start gap-4">
                <div class="size-10 shrink-0 bg-(--brand-soft) rounded-lg flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-map-pin" />
                </div>
                <div>
                  <p class="font-bold text-gray-900">Our Address</p>
                  <p class="text-gray-600 text-sm leading-relaxed">{{ business.address.replace(/\|/g, '') }}</p>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <div class="size-10 shrink-0 bg-(--brand-soft) rounded-lg flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-phone" />
                </div>
                <div>
                  <p class="font-bold text-gray-900">Phone Support</p>
                  <p class="text-gray-600 text-sm">{{ business.phone }}</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Map -->
          <div class="relative h-[400px] lg:h-auto min-h-[500px]">
            <div class="absolute inset-0 rounded-2xl overflow-hidden shadow-lg border-4 border-white bg-gray-200">
              <iframe
                src="https://www.google.com/maps?q=33.68397,72.9863121&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                title="Map of Geroz Salon"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Final CTA -->
      <section class="py-24 overflow-hidden relative">
        <div class="absolute inset-0 bg-(--brand-ink) opacity-5"></div>
        <div class="max-w-4xl mx-auto px-4 text-center relative z-10">
          <h2 class="text-4xl md:text-5xl font-serif font-bold text-gray-900 mb-8">Ready to Look Your Best?</h2>
          <p class="text-xl text-gray-600 mb-12">Book your session with our award-winning stylists and beauty experts today.</p>
          <div class="flex flex-col sm:flex-row justify-center gap-6">
            <a :href="phoneLink" class="inline-flex items-center justify-center px-10 py-5 bg-(--brand) hover:bg-(--brand-dark) text-white text-lg font-bold rounded-sm transition-all shadow-lg hover:shadow-xl focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)">
              Book Now via Phone
            </a>
            <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-10 py-5 bg-white border border-gray-200 hover:border-gray-300 text-gray-700 text-lg font-bold rounded-sm transition-all shadow-sm">
              View on Google Maps
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-gray-100 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-1 md:col-span-2">
            <h2 class="text-2xl font-serif font-bold text-gray-900 mb-4">{{ business.title }}</h2>
            <p class="text-gray-500 max-w-sm leading-relaxed mb-6">
              Expert beauty salon and spa services in F-11 Markaz, Islamabad. Professional hair care, makeup, and wellness treatments.
            </p>
            <div class="flex gap-4">
              <a :href="business.link" class="text-gray-400 hover:text-(--brand-ink) transition-colors">
                <UIcon name="i-lucide-star" class="size-6" />
                <span class="sr-only">Google Maps Profile</span>
              </a>
            </div>
          </div>
          <div>
            <h4 class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm font-medium">
              <li><a href="#about" class="text-gray-600 hover:text-(--brand-ink)">About Our Salon</a></li>
              <li><a href="#services" class="text-gray-600 hover:text-(--brand-ink)">Our Services</a></li>
              <li><a href="#reviews" class="text-gray-600 hover:text-(--brand-ink)">Client Reviews</a></li>
              <li><a href="#contact" class="text-gray-600 hover:text-(--brand-ink)">Location & Hours</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-6">Contact</h4>
            <ul class="space-y-4 text-sm font-medium text-gray-600">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="shrink-0 size-4 mt-0.5" />
                <span>{{ formattedAddress }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="shrink-0 size-4" />
                <span>{{ business.phone }}</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-gray-100 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-sm text-gray-400">&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex items-center gap-6 text-xs font-bold text-gray-400 uppercase tracking-widest">
            <span>Verified Business</span>
            <span>Islamabad F-11 Markaz</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --brand: v-bind('brandStyles["--brand"]');
  --brand-dark: v-bind('brandStyles["--brand-dark"]');
  --brand-soft: v-bind('brandStyles["--brand-soft"]');
  --brand-ink: v-bind('brandStyles["--brand-ink"]');
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.font-serif {
  font-family: ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
}
</style>
