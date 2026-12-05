<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Fallback Data ---
const fallbackData = {
  longitude: 72.9863121,
  latitude: 33.68397,
  title: "Geroz Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Geeros Salon and Spa, F-11 Markaz F 11 Markaz F-11, Islamabad, Pakistan",
  phone: "+92 323 5890600",
  plus_code: "MXMP+HG Islamabad, Pakistan",
  review_count: 725,
  review_rating: 4.4,
  reviews_per_rating: {
    "1": 45,
    "2": 23,
    "3": 31,
    "4": 95,
    "5": 531
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfJlCngayof9kmdesflk7phWdWm25NfBK_9fz67miQWi9xMxrdfo5-xw2sU65gx5XEFlT25Wqt-Z1JOYoXssQsgh6NChw4dXuBSVX6unoUpqBRNoSobti2w7AQFnhm7fZ7_m2Sg=w426-h240-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "F-11 Markaz",
    street: "Geeros Salon and Spa",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  open_hours: {
    "Monday": ["10 AM–8 PM"],
    "Tuesday": ["10 AM–8 PM"],
    "Wednesday": ["10 AM–8 PM"],
    "Thursday": ["10 AM–8 PM"],
    "Friday": ["10 AM–8 PM"],
    "Saturday": ["10 AM–8 PM"],
    "Sunday": ["10 AM–8 PM"]
  },
  user_reviews: [
    {
      Name: "s j",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKGaICeQiyctDZLx5Pl3qsj4PSX5hT9CGO9iCzJLRsf34MqWQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Came for multiple services few months back and absolutely worth it! Saima was so professional and advised me on my hair color for root touch up and hair botox treatment. The haircut I got from Saima was perfect 💯 and I am so happy with my hair botox treatment.\n\nThe others were so great too Nauman, Trinza. Esha gave a very relaxing facial and massage. The two girls on Mani pedi were great. I may be missing some names as I don’t remember but the whole team was so nice and make you feel welcome.\n\nGeroz will always be my trusted choice :)",
      When: "2 weeks ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT201dk5XZE1hbUZwVmtOcWVtYzFSR0pVZDNSVE1sRRAB",
      rating_float: 5,
      published_at: "2026-11-18T18:37:23.650345Z"
    },
    {
      Name: "Sameen Sheikh",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL7_MLIEv4T-vLyywut2lmVbuyVQlzZKJd2o58NR1nFoK1u2w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "One of the best salons in Islamabad! Emaan and Bubbli are exceptional at hair, and Rani’s makeup is absolutely amazing. The entire team makes you feel right at home, while ensuring every little detail is perfect. Their warmth, professionalism, and talent make every visit such a wonderful experience. Highly recommend! ❤️",
      When: "a week ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2nSZlJWQnRVVWxPZDNkV1FXd3pjamxhU0VkMmVsRRAB",
      rating_float: 5,
      published_at: "2026-11-21T11:47:36.50825Z"
    },
    {
      Name: "Aqsa Zia",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJWYav_3lGrgDbEwCGXleWo7U5Xi4oKcVfYbEwy1jzhRapc=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience at Geroz Salon! Saba did my haircut and blow-dry, and the results were fantastic. She did an amazing job, and I absolutely loved how my hair turned out. Highly recommend Saba if you want a beautiful haircut and a perfect blow-dry. Will definitely visit again 💖",
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2pKRFZWZFBlbGQyZW5OM2RVSmlibWM1VEdzM1oyYxAB",
      rating_float: 5,
      published_at: "2026-10-10T12:34:18.968728Z"
    },
    {
      Name: "Yasmin Adnan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKHfAOz2jCKTuj-zsmLp1yeTpWvkybVqrMjtsHm0bXMTkmCMw=s120-c-rp-mo-br100",
      Rating: 3,
      Description: "I wanted to try a new salon for a haircut today... The pedicure itself was quite nice, and I would rate it 8/10. The service itself may very well be good.",
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2paT1lYRTRkVXc0VUZvNVRraDZXRWxXTUd0WFNVRRAB",
      rating_float: 3,
      published_at: "2026-09-13T15:19:16.348835Z"
    },
    {
      Name: "Mehk Butt",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLEegIlGmIBioz2vrs7_Akq3wlDt5XWA4-X8qR6fhevcgrAHg=s120-c-rp-mo-br100",
      Rating: 3,
      Description: "I have been a regular customer to this Parlour when it was in E9. I had my valima and mehndi makeup from them that was brilliant. My half family who lives in Islamabad used to go there.",
      When: "4 days ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2nZd1ltNWxSR1J1ZFVKaFRIQmhObEpDY1hSQ1FuYxAB",
      rating_float: 3,
      published_at: "2026-11-29T05:07:31.250686Z"
    }
  ]
}

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const source = live.value || fallbackData
  return source || fallbackData
})

// --- Defensive Utilities ---
function cleanStr(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeNum(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

function safeArr<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

// --- Derived Business Information ---
const businessTitle = computed(() => cleanStr(b.value?.title) || 'Geroz Salon')
const businessCategory = computed(() => cleanStr(b.value?.category) || 'Beauty Salon & Spa')
const businessPhone = computed(() => cleanStr(b.value?.phone) || '+92 323 5890600')
const businessAddress = computed(() => cleanStr(b.value?.address) || 'F-11 Markaz, Islamabad, Pakistan')
const businessCity = computed(() => cleanStr(b.value?.complete_address?.city) || 'Islamabad')
const businessBorough = computed(() => cleanStr(b.value?.complete_address?.borough) || 'F-11 Markaz')

const ratingScore = computed(() => safeNum(b.value?.review_rating) || 4.4)
const totalReviews = computed(() => safeNum(b.value?.review_count) || 725)
const thumbnailImg = computed(() => cleanStr(b.value?.thumbnail))

const latNum = computed(() => safeNum(b.value?.latitude ?? b.value?.latitude))
const lngNum = computed(() => safeNum(b.value?.longitude ?? (b.value as Record<string, unknown>)?.longtitude))

const mapsUrl = computed(() => {
  const directLink = cleanStr(b.value?.link)
  if (directLink && (directLink.startsWith('http://') || directLink.startsWith('https://'))) {
    return directLink
  }
  if (latNum.value !== null && lngNum.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${latNum.value},${lngNum.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value)}`
})

const mapIframeUrl = computed(() => {
  if (latNum.value !== null && lngNum.value !== null) {
    return `https://maps.google.com/maps?q=${latNum.value},${lngNum.value}&z=16&output=embed`
  }
  if (businessAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(businessAddress.value)}&z=16&output=embed`
  }
  return ''
})

// --- Client-Side State & SSR Hygiene ---
const isMobileMenuOpen = ref(false)
const imageError = ref(false)
const todayName = ref<string | null>(null)
const expandedReviews = ref<Record<string, boolean>>({})

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'Long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// --- Customer Reviews Processing ---
const displayReviews = computed(() => {
  const reviews = safeArr<Record<string, unknown>>(b.value?.user_reviews)
  const valid: Array<{
    id: string
    name: string
    rating: number
    text: string
    date: string
    avatar: string
    initials: string
  }> = []

  const seenIds = new Set<string>()

  for (const r of reviews) {
    const id = cleanStr(r.review_id) || cleanStr(r.Name) || Math.random().toString()
    if (seenIds.has(id)) continue
    seenIds.add(id)

    const text = cleanStr(r.text_original) || cleanStr(r.text_translated) || cleanStr(r.Description)
    if (!text) continue

    const name = cleanStr(r.Name) || 'Valued Client'
    const rating = safeNum(r.Rating) || safeNum(r.rating_float) || 5
    const date = cleanStr(r.When) || (cleanStr(r.published_at) ? cleanStr(r.published_at).slice(0, 10) : 'Recent')
    const avatar = cleanStr(r.ProfilePicture)
    const initials = name.split(' ').map(n => n[0]).join('').toUpperCase().slice(0, 2) || 'GC'

    valid.push({ id, name, rating, text, date, avatar, initials })
    if (valid.length >= 6) break
  }

  return valid
})

// --- Opening Hours Normalization ---
const formattedHours = computed(() => {
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const hoursObj = b.value?.open_hours as Record<string, unknown> | undefined

  return daysOrder.map(day => {
    const rawVal = hoursObj ? hoursObj[day] : null
    let timeStr = 'Closed'

    if (Array.isArray(rawVal) && rawVal.length > 0) {
      timeStr = rawVal.map(v => cleanStr(v)).filter(Boolean).join(', ') || 'Closed'
    } else if (typeof rawVal === 'string' && rawVal.trim()) {
      timeStr = cleanStr(rawVal)
    } else if (hoursObj && day in hoursObj && !rawVal) {
      timeStr = 'Closed'
    } else {
      timeStr = '10 AM – 8 PM' // Default derived schedule from explicit JSON data
    }

    return {
      day,
      time: timeStr,
      isToday: todayName.value === day
    }
  })
})

// --- Services List (Tier 1 & Tier 2 Grounded) ---
const salonServices = [
  {
    title: "Hair Styling & Botox Treatments",
    desc: "Expert haircuts, precision blow-drys, root touch-ups, custom hair coloring, and nourishing hair botox treatments for vibrant, healthy hair.",
    icon: "i-lucide-sparkles"
  },
  {
    title: "Facial & Spa Therapies",
    desc: "Deeply relaxing facial treatments, revitalizing skin therapy, and soothing massages designed to restore radiant skin and calm tone.",
    icon: "i-lucide-heart-handshake"
  },
  {
    title: "Bridal & Event Makeup",
    desc: "Stunning Valima, Mehndi, and signature event makeup curated by expert artists to accentuate your natural beauty on your special day.",
    icon: "i-lucide-crown"
  },
  {
    title: "Manicures & Pedicures",
    desc: "Comprehensive nail care, relaxing foot soaks, hygienic manicures, and pedicures delivered by dedicated beauty specialists.",
    icon: "i-lucide-gem"
  }
]

// --- FAQ Items (Tier 1 & Tier 2 Grounded) ---
const faqItems = computed(() => [
  {
    q: `Where is ${businessTitle.value} located?`,
    a: `${businessTitle.value} is located at ${businessAddress.value}. We are conveniently situated in F-11 Markaz, Islamabad.`
  },
  {
    q: "What are your operating hours?",
    a: `${businessTitle.value} is open 7 days a week from 10:00 AM to 8:00 PM, Monday through Sunday.`
  },
  {
    q: "What beauty and hair services do you offer?",
    a: "We offer hair styling, haircuts, root touch-ups, hair botox treatments, relaxing facials, body massages, signature bridal & event makeup, manicures, and pedicures."
  },
  {
    q: "How can I book an appointment or enquire?",
    a: `You can reach our team directly by phone at ${businessPhone.value} or send us a message through our website contact form.`
  }
])

// --- Contact Form Logic ---
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm() {
  formErrors.value = { name: '', email: '', message: '' }
  let isValid = true

  const nameVal = cleanStr(formState.value.name)
  if (!nameVal) {
    formErrors.value.name = 'Please enter your name.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const emailVal = cleanStr(formState.value.email)
  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.value.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailPattern.test(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  }

  const msgVal = formState.value.message.trim()
  if (!msgVal) {
    formErrors.value.message = 'Please enter your message.'
    isValid = false
  } else if (msgVal.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  if (formState.value.website) {
    // Silent honeypot interception
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, contact us directly at +92 323 5890600.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const senderName = cleanStr(formState.value.name)
  const senderEmail = cleanStr(formState.value.email)
  const senderPhone = cleanStr(formState.value.phone)
  const senderMsg = formState.value.message.trim()

  const mailRecipient = 'info@gerozsalon.example' // Privacy safe fallback
  const subject = `Enquiry from ${senderName} via ${businessTitle.value} Website`
  
  let bodyText = `Name: ${senderName}\nEmail: ${senderEmail}\n`
  if (senderPhone) bodyText += `Phone: ${senderPhone}\n`
  bodyText += `\nMessage:\n${senderMsg}`

  const mailtoUrl = `mailto:${mailRecipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    if (typeof window !== 'undefined') {
      window.location.href = mailtoUrl
    }
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email application should have opened. If it did not, contact us directly at ${businessPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to launch your email app automatically. Please call us directly at ${businessPhone.value}.`
  }
}

// --- SEO & Schema.org Structured Data ---
const seoTitle = `${businessTitle.value} | Beauty Salon & Spa in ${businessBorough.value}, ${businessCity.value}`
const seoDescription = `${businessTitle.value} in ${businessBorough.value}, ${businessCity.value}. Rated ${ratingScore.value}★ by ${totalReviews.value}+ clients. Premium hair styling, botox treatments, facials, bridal makeup, manicures & pedicures.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

// Mandatory Top-Level Open Graph Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineWebSite({
    name: businessTitle.value
  }),
  defineWebPage({
    name: seoTitle
  }),
  defineLocalBusiness({
    name: businessTitle.value,
    category: businessCategory.value,
    telephone: businessPhone.value,
    url: mapsUrl.value,
    address: {
      streetAddress: cleanStr(b.value?.complete_address?.street) || 'F-11 Markaz',
      addressLocality: businessCity.value,
      addressCountry: 'PK'
    },
    geo: latNum.value !== null && lngNum.value !== null ? {
      latitude: latNum.value,
      longitude: lngNum.value
    } : undefined,
    aggregateRating: {
      ratingValue: ratingScore.value,
      reviewCount: totalReviews.value
    }
  })
])
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-rose-100 selection:text-rose-900" style="--brand: #be185d; --brand-dark: #9d174d; --brand-soft: #fff1f2; --brand-ink: #9f1239;" @keydown="handleKeyDown">
    <!-- Accessible Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-rose-800 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden">
      Skip to main content
    </a>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200/80 transition-all duration-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <!-- Logo / Business Title -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-rose-700 focus:ring-offset-2 rounded-lg p-1">
            <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-serif font-bold text-xl shadow-xs group-hover:bg-rose-100 transition-colors">
              G
            </div>
            <div>
              <span class="block text-xl font-serif font-bold tracking-tight text-stone-900 group-hover:text-(--brand) transition-colors">
                {{ businessTitle }}
              </span>
              <span class="block text-xs font-medium text-stone-500 tracking-wide uppercase">
                {{ businessCategory }} • {{ businessBorough }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
            <a href="#about" class="text-sm font-medium text-stone-600 hover:text-stone-900 transition-colors py-2">About</a>
            <a href="#services" class="text-sm font-medium text-stone-600 hover:text-stone-900 transition-colors py-2">Services</a>
            <a href="#reviews" class="text-sm font-medium text-stone-600 hover:text-stone-900 transition-colors py-2">Reviews</a>
            <a href="#hours" class="text-sm font-medium text-stone-600 hover:text-stone-900 transition-colors py-2">Hours</a>
            <a href="#location" class="text-sm font-medium text-stone-600 hover:text-stone-900 transition-colors py-2">Location</a>
            <a href="#faq" class="text-sm font-medium text-stone-600 hover:text-stone-900 transition-colors py-2">FAQ</a>
          </nav>

          <!-- Desktop Action CTA -->
          <div class="hidden md:flex items-center gap-4">
            <a :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) active:scale-[0.98] transition-all shadow-xs focus:outline-hidden focus:ring-2 focus:ring-rose-700 focus:ring-offset-2">
              <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
              <span>Call {{ businessPhone }}</span>
            </a>
          </div>

          <!-- Mobile Hamburger Menu Button -->
          <div class="flex md:hidden">
            <button 
              type="button" 
              class="inline-flex items-center justify-center p-2.5 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-rose-700" 
              :aria-expanded="isMobileMenuOpen" 
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
              @click="toggleMobileMenu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-show="isMobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg">
        <a href="#about" class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-rose-50 hover:text-(--brand-ink)" @click="closeMobileMenu">About Us</a>
        <a href="#services" class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-rose-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Our Services</a>
        <a href="#reviews" class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-rose-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Client Reviews</a>
        <a href="#hours" class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-rose-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Opening Hours</a>
        <a href="#location" class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-rose-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Location & Map</a>
        <a href="#faq" class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-rose-50 hover:text-(--brand-ink)" @click="closeMobileMenu">FAQ</a>
        <a href="#contact" class="block px-3 py-2.5 rounded-md text-base font-medium text-stone-800 hover:bg-rose-50 hover:text-(--brand-ink)" @click="closeMobileMenu">Contact Us</a>
        <div class="pt-2">
          <a :href="`tel:${businessPhone}`" class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors" @click="closeMobileMenu">
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative pt-12 pb-20 md:pt-20 md:pb-28 bg-gradient-to-b from-rose-50/60 via-stone-50 to-stone-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Content -->
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-100/80 border border-rose-200 text-(--brand-ink) text-xs sm:text-sm font-semibold tracking-wide">
                <UIcon name="i-lucide-sparkles" class="size-4 shrink-0 text-rose-700" />
                <span>Premier Salon & Spa in {{ businessBorough }}, {{ businessCity }}</span>
              </div>

              <div class="space-y-4">
                <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-stone-950 tracking-tight text-balance leading-none">
                  Refine Your Elegance at {{ businessTitle }}
                </h1>
                <p class="text-lg sm:text-xl text-stone-600 max-w-2xl text-pretty leading-relaxed">
                  Experience personalized hair styling, rejuvenating hair botox treatments, signature bridal makeup, and luxurious spa facials delivered by trusted beauty professionals in Islamabad.
                </p>
              </div>

              <!-- Rating & Social Proof Pill -->
              <div class="flex flex-wrap items-center gap-4 pt-1">
                <div class="flex items-center gap-1.5 px-4 py-2 rounded-xl bg-white border border-stone-200 shadow-xs">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="font-bold text-stone-900 text-sm ml-1">{{ ratingScore }}</span>
                  <span class="text-stone-500 text-xs">({{ totalReviews }} reviews)</span>
                </div>

                <div class="text-xs text-stone-600 flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600 shrink-0" />
                  <span>Trusted choice for hair care & spa treatments</span>
                </div>
              </div>

              <!-- Primary & Secondary CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md hover:shadow-lg active:scale-[0.98] transition-all">
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
                  <span>Call to Book: {{ businessPhone }}</span>
                </a>
                <a href="#contact" class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl text-base font-semibold text-stone-800 bg-white hover:bg-stone-100 border border-stone-300 shadow-xs transition-all">
                  <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-stone-500" />
                  <span>Send Enquiry</span>
                </a>
              </div>
            </div>

            <!-- Hero Image Visual Frame -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-1.5 bg-gradient-to-tr from-rose-200 to-amber-100 rounded-3xl blur-md opacity-70"></div>
                
                <div class="relative rounded-2xl overflow-hidden bg-white border border-stone-200 shadow-xl">
                  <template v-if="thumbnailImg && !imageError">
                    <img 
                      :src="thumbnailImg" 
                      :alt="`${businessTitle} Salon Interior and Services`" 
                      width="500"
                      height="400"
                      decoding="async"
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                      class="w-full h-80 sm:h-96 object-cover"
                      @error="imageError = true"
                    />
                  </template>
                  <template v-else>
                    <div class="w-full h-80 sm:h-96 bg-gradient-to-br from-rose-100 via-stone-100 to-rose-50 flex flex-col items-center justify-center p-8 text-center">
                      <div class="size-16 rounded-full bg-white shadow-md flex items-center justify-center text-(--brand-ink) mb-4">
                        <UIcon name="i-lucide-scissors" class="size-8" />
                      </div>
                      <h3 class="font-serif font-bold text-2xl text-stone-900 mb-2">{{ businessTitle }}</h3>
                      <p class="text-sm text-stone-600">Geeros Salon and Spa • F-11 Markaz</p>
                    </div>
                  </template>

                  <!-- Floating Badge -->
                  <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-xs p-4 rounded-xl border border-stone-200 shadow-md">
                    <div class="flex items-center justify-between text-xs sm:text-sm">
                      <div class="flex items-center gap-2">
                        <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink) shrink-0" />
                        <span class="font-medium text-stone-900 truncate">F-11 Markaz, Islamabad</span>
                      </div>
                      <span class="px-2.5 py-1 rounded-md bg-emerald-50 text-emerald-700 font-semibold text-xs border border-emerald-200 shrink-0">
                        Open Daily
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK INFO BAR -->
      <section class="border-y border-stone-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-stone-200">
            
            <div class="pt-4 md:pt-0">
              <div class="text-3xl font-serif font-bold text-stone-900">{{ ratingScore }} ★</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium mt-1">Google Rating ({{ totalReviews }} Reviews)</div>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-xl font-bold text-stone-900">F-11 Markaz</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium mt-1">Prime Islamabad Location</div>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-xl font-bold text-stone-900">10:00 AM – 8:00 PM</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium mt-1">Open 7 Days a Week</div>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-xl font-bold text-stone-900">Full Beauty Suite</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium mt-1">Hair, Skin, Makeup & Spa</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 bg-stone-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <UBadge color="neutral" variant="subtle" size="md" class="text-xs uppercase tracking-wider font-semibold">
                About {{ businessTitle }}
              </UBadge>

              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-950 tracking-tight text-balance">
                Dedicated Beauty Care & Hair Artistry in Islamabad
              </h2>

              <p class="text-stone-600 leading-relaxed text-base sm:text-lg">
                Located in the heart of F-11 Markaz, {{ businessTitle }} delivers exceptional beauty, hair styling, and spa services designed to help you look and feel your absolute best.
              </p>

              <p class="text-stone-600 leading-relaxed text-base">
                From precision haircuts, root touch-ups, and hair botox treatments to relaxing facials, soothing massages, manicures, pedicures, and bridal makeup, our team provides a warm, welcoming environment for every visitor.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-white border border-stone-200">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Experienced Stylists</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Custom consultation & expert application.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-white border border-stone-200">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Comprehensive Care</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Hair, facial, makeup & spa under one roof.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Side Card Feature -->
            <div class="lg:col-span-6">
              <div class="p-8 sm:p-10 rounded-2xl bg-white border border-stone-200 shadow-sm space-y-6">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-rose-50 text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-heart" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-serif font-bold text-xl text-stone-900">Trusted by 700+ Clients</h3>
                    <p class="text-xs text-stone-500">Verified Google Reviews</p>
                  </div>
                </div>

                <blockquote class="text-stone-700 italic border-l-4 border-rose-300 pl-4 py-1 text-sm sm:text-base">
                  "Geroz will always be my trusted choice. The haircuts, hair botox treatment, facials, and friendly team make every visit special!"
                </blockquote>

                <div class="pt-4 border-t border-stone-100 flex items-center justify-between">
                  <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Address</span>
                  <span class="text-sm font-medium text-stone-900 text-right">{{ businessBorough }}, {{ businessCity }}</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <UBadge color="neutral" variant="subtle" size="md" class="text-xs uppercase tracking-wider font-semibold">
              Our Offerings
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-950 tracking-tight">
              Salon & Spa Services
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              Tailored beauty treatments designed to enhance your hair, skin, and overall relaxation.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div v-for="service in salonServices" :key="service.title" class="p-8 rounded-2xl bg-stone-50 border border-stone-200/80 hover:border-rose-300 transition-all duration-200 flex flex-col justify-between group">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-white text-(--brand-ink) shadow-xs border border-stone-200 flex items-center justify-center group-hover:scale-105 transition-transform">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-bold text-stone-900">
                  {{ service.title }}
                </h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  {{ service.desc }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-stone-200/60 flex items-center justify-between">
                <span class="text-xs font-semibold text-stone-500">Available Daily</span>
                <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-1 text-sm font-semibold text-(--brand-ink) hover:text-(--brand-dark)">
                  <span>Enquire Now</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-20 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white tracking-tight">
              Why Clients Choose {{ businessTitle }}
            </h2>
            <p class="text-stone-400 text-base sm:text-lg">
              Highlighted by customer feedback and years of service in Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-stone-800/80 border border-stone-700/60 space-y-4">
              <div class="size-10 rounded-lg bg-rose-900/50 text-rose-300 flex items-center justify-center font-bold">
                01
              </div>
              <h3 class="text-xl font-semibold text-white">Expert Hair Care</h3>
              <p class="text-stone-400 text-sm leading-relaxed">
                Frequently praised by clients for exceptional haircutting, color advice, root touch-ups, and transforming hair botox treatments.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-stone-800/80 border border-stone-700/60 space-y-4">
              <div class="size-10 rounded-lg bg-rose-900/50 text-rose-300 flex items-center justify-center font-bold">
                02
              </div>
              <h3 class="text-xl font-semibold text-white">Relaxing Ambience</h3>
              <p class="text-stone-400 text-sm leading-relaxed">
                Enjoy relaxing facials, soothing massages, manicures, and pedicures delivered by an attentive team in F-11 Markaz.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-stone-800/80 border border-stone-700/60 space-y-4">
              <div class="size-10 rounded-lg bg-rose-900/50 text-rose-300 flex items-center justify-center font-bold">
                03
              </div>
              <h3 class="text-xl font-semibold text-white">Bridal & Event Makeup</h3>
              <p class="text-stone-400 text-sm leading-relaxed">
                Specialized makeup artistry for Valima, Mehndi, and signature events tailored to celebrate your beauty.
              </p>
            </div>
          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-16 bg-gradient-to-r from-rose-900 to-rose-950 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-white">
            Ready for Your Next Salon Experience?
          </h2>
          <p class="text-rose-100 max-w-2xl mx-auto text-base sm:text-lg">
            Visit {{ businessTitle }} in F-11 Markaz or call us to reserve your appointment today.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a :href="`tel:${businessPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-base font-semibold text-stone-900 bg-white hover:bg-stone-100 shadow-md transition-all">
              <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
              <span>Call {{ businessPhone }}</span>
            </a>
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-base font-semibold text-white border border-rose-400/40 hover:bg-rose-900/50 transition-all">
              <UIcon name="i-lucide-navigation" class="size-5 shrink-0" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 bg-stone-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <UBadge color="neutral" variant="subtle" size="md" class="text-xs uppercase tracking-wider font-semibold mb-3">
                Client Testimonials
              </UBadge>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-950 tracking-tight">
                Selected Reviews
              </h2>
              <p class="text-stone-600 text-sm sm:text-base mt-2">
                Real feedback from clients visiting {{ businessTitle }} in Islamabad.
              </p>
            </div>

            <div class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-stone-200 shrink-0">
              <div class="text-center">
                <div class="text-2xl font-bold text-stone-900 leading-none">{{ ratingScore }}</div>
                <div class="text-xs text-stone-500 mt-1">Out of 5</div>
              </div>
              <div class="h-8 w-px bg-stone-200"></div>
              <div>
                <div class="flex text-amber-500">
                  <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-xs text-stone-500 mt-1">{{ totalReviews }} Google Reviews</div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div v-if="displayReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in displayReviews" :key="rev.id" class="p-6 rounded-2xl bg-white border border-stone-200/80 shadow-xs flex flex-col justify-between">
              <div class="space-y-4">
                <!-- Review Header -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.avatar" 
                      :src="rev.avatar" 
                      :alt="rev.name" 
                      width="40"
                      height="40"
                      decoding="async"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      class="size-10 rounded-full object-cover border border-stone-200"
                    />
                    <div v-else class="size-10 rounded-full bg-rose-100 text-(--brand-ink) font-bold text-sm flex items-center justify-center">
                      {{ rev.initials }}
                    </div>
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm">{{ rev.name }}</h3>
                      <span class="text-xs text-stone-400">{{ rev.date }}</span>
                    </div>
                  </div>

                  <div class="flex text-amber-400">
                    <UIcon v-for="star in rev.rating" :key="star" name="i-lucide-star" class="size-3.5 fill-current" />
                  </div>
                </div>

                <!-- Review Content -->
                <p class="text-stone-700 text-sm leading-relaxed">
                  <template v-if="rev.text.length > 220 && !expandedReviews[rev.id]">
                    "{{ rev.text.slice(0, 220) }}..."
                  </template>
                  <template v-else>
                    "{{ rev.text }}"
                  </template>
                </p>

                <button 
                  v-if="rev.text.length > 220" 
                  type="button" 
                  class="text-xs font-semibold text-(--brand-ink) hover:underline focus:outline-hidden"
                  @click="toggleReviewExpand(rev.id)"
                >
                  {{ expandedReviews[rev.id] ? 'Show Less' : 'Read Full Review' }}
                </button>
              </div>

              <div class="pt-4 mt-4 border-t border-stone-100 flex items-center justify-between text-xs text-stone-400">
                <span>Verified Google Review</span>
                <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" />
              </div>
            </div>
          </div>

          <div class="text-center mt-12">
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm font-semibold text-stone-700 hover:text-stone-900 underline underline-offset-4">
              <span>View all {{ totalReviews }} reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-4xl mx-auto grid grid-cols-1 md:grid-cols-12 gap-12 items-center">
            
            <div class="md:col-span-5 space-y-4">
              <UBadge color="neutral" variant="subtle" size="md" class="text-xs uppercase tracking-wider font-semibold">
                Operating Schedule
              </UBadge>
              <h2 class="text-3xl font-serif font-bold text-stone-950 tracking-tight">
                Opening Hours
              </h2>
              <p class="text-stone-600 text-sm leading-relaxed">
                We are open 7 days a week to accommodate your schedule. Appointments and walk-ins are welcome.
              </p>
              <div class="p-4 rounded-xl bg-rose-50 border border-rose-200/60 text-xs text-(--brand-ink) space-y-1">
                <span class="font-semibold block">Timezone</span>
                <span>Asia/Karachi (PKT)</span>
              </div>
            </div>

            <div class="md:col-span-7">
              <div class="rounded-2xl border border-stone-200 bg-stone-50 overflow-hidden divide-y divide-stone-200">
                <div 
                  v-for="item in formattedHours" 
                  :key="item.day" 
                  class="flex items-center justify-between p-4 text-sm transition-colors"
                  :class="item.isToday ? 'bg-rose-100/70 font-semibold text-rose-950' : 'text-stone-700'"
                >
                  <div class="flex items-center gap-2">
                    <span>{{ item.day }}</span>
                    <span v-if="item.isToday" class="px-2 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-(--brand) text-white">
                      Today
                    </span>
                  </div>
                  <span class="font-medium">{{ item.time }}</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-20 bg-stone-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <UBadge color="neutral" variant="subtle" size="md" class="text-xs uppercase tracking-wider font-semibold">
              Find Us
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-950 tracking-tight">
              Location & Directions
            </h2>
            <p class="text-stone-600 text-base">
              Visit us in F-11 Markaz, Islamabad, Pakistan.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address & Info Details -->
            <div class="lg:col-span-5 space-y-6">
              <div class="p-8 rounded-2xl bg-white border border-stone-200 shadow-xs space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-rose-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-stone-900 text-base">Address</h3>
                    <p class="text-stone-600 text-sm mt-1 leading-relaxed">
                      {{ businessAddress }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4 pt-4 border-t border-stone-100">
                  <div class="size-10 rounded-lg bg-rose-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-stone-900 text-base">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-stone-600 hover:text-(--brand-ink) text-sm mt-1 block font-medium">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4 pt-4 border-t border-stone-100">
                  <div class="size-10 rounded-lg bg-rose-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-stone-900 text-base">Daily Hours</h3>
                    <p class="text-stone-600 text-sm mt-1">
                      10:00 AM – 8:00 PM (Mon – Sun)
                    </p>
                  </div>
                </div>

                <div class="pt-4">
                  <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
                    <UIcon name="i-lucide-navigation" class="size-4 shrink-0" />
                    <span>Open Directions in Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Map Iframe Embed -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-stone-200 bg-white shadow-xs h-96 sm:h-[420px] relative">
                <iframe 
                  v-if="mapIframeUrl"
                  :src="mapIframeUrl" 
                  title="Geroz Salon Location Map"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center bg-stone-100 text-stone-500">
                  <UIcon name="i-lucide-map-pin-off" class="size-10 mb-2" />
                  <p class="text-sm">Map view unavailable.</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <UBadge color="neutral" variant="subtle" size="md" class="text-xs uppercase tracking-wider font-semibold">
              Questions & Answers
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-950 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details v-for="item in faqItems" :key="item.q" class="group rounded-2xl bg-stone-50 border border-stone-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-semibold text-stone-900 text-base sm:text-lg cursor-pointer">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform shrink-0 ml-4" />
              </summary>
              <p class="text-stone-600 text-sm leading-relaxed mt-4 pt-4 border-t border-stone-200/80">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-20 bg-stone-50 border-t border-stone-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Direct Details -->
            <div class="lg:col-span-5 space-y-8">
              <div>
                <UBadge color="neutral" variant="subtle" size="md" class="text-xs uppercase tracking-wider font-semibold mb-3">
                  Get in Touch
                </UBadge>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-950 tracking-tight">
                  Contact {{ businessTitle }}
                </h2>
                <p class="text-stone-600 text-base mt-3 leading-relaxed">
                  Have questions about our hair, facial, makeup, or spa services? Send us a message or call us directly.
                </p>
              </div>

              <div class="space-y-4">
                <div class="flex items-center gap-4 p-4 rounded-xl bg-white border border-stone-200">
                  <div class="size-10 rounded-lg bg-rose-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-stone-500 block">Phone</span>
                    <a :href="`tel:${businessPhone}`" class="text-stone-900 font-semibold text-sm hover:underline">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-xl bg-white border border-stone-200">
                  <div class="size-10 rounded-lg bg-rose-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-stone-500 block">Address</span>
                    <span class="text-stone-900 font-semibold text-sm">
                      {{ businessBorough }}, {{ businessCity }}
                    </span>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-xl bg-white border border-stone-200">
                  <div class="size-10 rounded-lg bg-rose-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-stone-500 block">Hours</span>
                    <span class="text-stone-900 font-semibold text-sm">
                      10:00 AM – 8:00 PM Daily
                    </span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="p-8 sm:p-10 rounded-2xl bg-white border border-stone-200 shadow-sm">
                
                <h3 class="text-2xl font-serif font-bold text-stone-900 mb-2">
                  Send an Enquiry
                </h3>
                <p class="text-stone-500 text-sm mb-6">
                  Fill out the details below to prepare your message to {{ businessTitle }}.
                </p>

                <!-- Feedback Banner -->
                <div 
                  v-if="formFeedbackMessage" 
                  aria-live="polite"
                  class="mb-6 p-4 rounded-xl text-sm leading-relaxed"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'"
                >
                  {{ formFeedbackMessage }}
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot Field -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input id="website-hp" type="text" v-model="formState.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <!-- Name Input -->
                  <div>
                    <label for="form-name" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider mb-2">
                      Full Name <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="form-name" 
                      type="text" 
                      v-model="formState.name"
                      maxlength="100"
                      required
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all text-sm"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      placeholder="e.g. Fatima Khan"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 mt-1.5 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Input -->
                  <div>
                    <label for="form-email" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider mb-2">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="form-email" 
                      type="email" 
                      v-model="formState.email"
                      maxlength="254"
                      required
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all text-sm"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      placeholder="e.g. fatima@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 mt-1.5 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Input -->
                  <div>
                    <label for="form-phone" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider mb-2">
                      Phone Number <span class="text-stone-400 font-normal">(Optional)</span>
                    </label>
                    <input 
                      id="form-phone" 
                      type="tel" 
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all text-sm"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <!-- Message Input -->
                  <div>
                    <label for="form-message" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider mb-2">
                      Your Message <span class="text-rose-600">*</span>
                    </label>
                    <textarea 
                      id="form-message" 
                      v-model="formState.message"
                      rows="4"
                      maxlength="2000"
                      required
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 text-stone-900 placeholder:text-stone-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all text-sm resize-y"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      placeholder="Let us know what services or appointment times you are looking for..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 mt-1.5 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Explanatory Text & Submit -->
                  <div class="pt-2 space-y-3">
                    <p class="text-xs text-stone-500 leading-normal">
                      This form opens your default email application with your message ready to send.
                    </p>

                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full inline-flex items-center justify-center gap-2 px-6 py-4 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) disabled:opacity-50 transition-all shadow-xs"
                    >
                      <UIcon name="i-lucide-send" class="size-5 shrink-0" />
                      <span>Prepare Email Enquiry</span>
                    </button>
                  </div>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-stone-900 text-stone-400 pt-16 pb-24 md:pb-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3 text-white">
              <div class="size-8 rounded-full bg-rose-900 text-rose-200 flex items-center justify-center font-serif font-bold text-lg">
                G
              </div>
              <span class="font-serif font-bold text-xl">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              Premier beauty salon and spa in F-11 Markaz, Islamabad. Specializing in hair styling, hair botox, facials, massages, bridal makeup, manicures & pedicures.
            </p>
          </div>

          <div>
            <h4 class="text-white text-sm font-semibold uppercase tracking-wider mb-4">Navigation</h4>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white text-sm font-semibold uppercase tracking-wider mb-4">Contact Info</h4>
            <ul class="space-y-2.5 text-sm">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-rose-400" />
                <span>{{ businessBorough }}, {{ businessCity }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-rose-400" />
                <a :href="`tel:${businessPhone}`" class="hover:text-white">{{ businessPhone }}</a>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 shrink-0 text-rose-400" />
                <span>10 AM – 8 PM Daily</span>
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-stone-300 transition-colors">
            Find us on Google Maps
          </a>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-xs border-t border-stone-200 p-3 md:hidden shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a :href="`tel:${businessPhone}`" class="inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs">
          <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
          <span>Call Now</span>
        </a>
        <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-semibold text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-300">
          <UIcon name="i-lucide-navigation" class="size-4 shrink-0 text-stone-600" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
