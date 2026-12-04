<template>
  <div class="min-h-screen bg-white text-gray-900 selection:bg-rose-100 selection:text-rose-900">
    <!-- Header / Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="w-10 h-10 rounded-full bg-rose-50 flex items-center justify-center text-rose-600 font-bold text-lg group-hover:bg-rose-100 transition-colors">
            G
          </div>
          <div class="flex flex-col">
            <span class="font-serif text-xl font-bold tracking-tight text-gray-900">Geroz Salon</span>
            <span class="text-xs text-rose-600 font-medium tracking-widest uppercase">Salon & Spa</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Hours</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${business.phone}`" class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium text-white bg-rose-600 hover:bg-rose-700 rounded-full shadow-sm transition-all hover:shadow">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden p-2 text-gray-600 hover:text-gray-900">
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-600 hover:text-rose-600">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-600 hover:text-rose-600">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-600 hover:text-rose-600">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-600 hover:text-rose-600">Hours</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-600 hover:text-rose-600">Contact</a>
        <div class="pt-2">
          <a :href="`tel:${business.phone}`" class="w-full inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium text-white bg-rose-600 hover:bg-rose-700 rounded-full shadow-sm">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="relative overflow-hidden bg-gradient-to-b from-rose-50/50 to-white py-20 lg:py-32">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <div class="lg:col-span-7 space-y-8">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
              <UIcon name="i-lucide-sparkles" class="w-3.5 h-3.5" />
              Premier Beauty Salon & Spa in Islamabad
            </div>
            <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-gray-900 leading-tight">
              Elevate Your Beauty & <span class="text-rose-600 italic">Wellness</span> Experience
            </h1>
            <p class="text-lg text-gray-600 max-w-xl leading-relaxed">
              Step into Geroz Salon located in F-11 Markaz, Islamabad. From professional hair styling and treatments to luxurious manicures, pedicures, and soothing massages, our expert team is dedicated to making you look and feel your absolute best.
            </p>
            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
              <a :href="`tel:${business.phone}`" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-white bg-rose-600 hover:bg-rose-700 rounded-full shadow-md transition-all hover:shadow-lg">
                <UIcon name="i-lucide-calendar" class="w-5 h-5 mr-2" />
                Call to Book: {{ business.phone }}
              </a>
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium text-gray-700 bg-white hover:bg-gray-50 border border-gray-200 rounded-full shadow-sm transition-all">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-rose-600" />
                Get Directions
              </a>
            </div>
            
            <!-- Highlights bar -->
            <div class="pt-6 border-t border-gray-200/60 grid grid-cols-3 gap-6">
              <div>
                <div class="flex items-center gap-1 text-amber-500 font-bold text-xl">
                  <span>{{ business.review_rating }}</span>
                  <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <p class="text-xs text-gray-500 mt-1">Google Rating ({{ business.review_count }}+ reviews)</p>
              </div>
              <div>
                <div class="font-bold text-xl text-gray-900">F-11</div>
                <p class="text-xs text-gray-500 mt-1">Markaz, Islamabad</p>
              </div>
              <div>
                <div class="font-bold text-xl text-gray-900">Daily</div>
                <p class="text-xs text-gray-500 mt-1">Open 10 AM - 8 PM</p>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5 relative">
            <div class="relative mx-auto max-w-md lg:max-w-none">
              <div class="absolute -inset-4 rounded-3xl bg-gradient-to-tr from-rose-200 to-amber-100 opacity-50 blur-lg -z-10"></div>
              <img 
                :src="business.thumbnail" 
                alt="Geroz Salon Interior and Setup" 
                class="rounded-3xl shadow-xl w-full h-[420px] object-cover border border-white/80"
                loading="lazy"
              />
              <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-lg border border-gray-100 flex items-center gap-3">
                <div class="w-12 h-12 rounded-full bg-rose-50 flex items-center justify-center text-rose-600">
                  <UIcon name="i-lucide-award" class="w-6 h-6" />
                </div>
                <div>
                  <h4 class="text-sm font-bold text-gray-900">Trusted Stylists</h4>
                  <p class="text-xs text-gray-500">Expert hair, makeup & spa care</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Trust / Highlights Section -->
    <section class="py-12 bg-gray-50 border-y border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
            <div class="text-3xl font-serif font-bold text-rose-600 mb-1">4.4 / 5</div>
            <div class="text-sm text-gray-600 font-medium">Customer Rating</div>
            <div class="flex justify-center gap-1 mt-2 text-amber-400">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
            </div>
          </div>
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
            <div class="text-3xl font-serif font-bold text-rose-600 mb-1">725+</div>
            <div class="text-sm text-gray-600 font-medium">Verified Reviews</div>
            <p class="text-xs text-gray-400 mt-2">Loved by Islamabad clients</p>
          </div>
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
            <div class="text-3xl font-serif font-bold text-rose-600 mb-1">10 AM</div>
            <div class="text-sm text-gray-600 font-medium">Opening Time Daily</div>
            <p class="text-xs text-gray-400 mt-2">Closes securely at 8 PM</p>
          </div>
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
            <div class="text-3xl font-serif font-bold text-rose-600 mb-1">Full Spa</div>
            <div class="text-sm text-gray-600 font-medium">& Beauty Services</div>
            <p class="text-xs text-gray-400 mt-2">Hair, Nails, Facials & More</p>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 lg:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <div class="lg:col-span-6 relative">
            <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-rose-50 aspect-[4/3]">
              <img 
                :src="business.thumbnail" 
                alt="Geroz Salon & Spa Atmosphere" 
                class="w-full h-full object-cover"
                loading="lazy"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent flex items-end p-8">
                <div class="text-white">
                  <p class="text-sm font-medium uppercase tracking-wider text-rose-200">Welcome To</p>
                  <h3 class="text-2xl font-serif font-bold">Geroz Salon and Spa</h3>
                </div>
              </div>
            </div>
          </div>
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
              About Our Salon
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Your Destination for Professional Beauty & Relaxation
            </h2>
            <p class="text-gray-600 leading-relaxed">
              Situated in the heart of F-11 Markaz, Islamabad, Geroz Salon provides an exquisite atmosphere where luxury meets professionalism. Whether you are looking for a complete hair makeover, root touch-ups, specialized hair treatments like botox, or rejuvenating facials, our skilled stylists and therapists ensure every detail is tailored to perfection.
            </p>
            <p class="text-gray-600 leading-relaxed">
              We pride ourselves on creating a welcoming space where you can unwind, refresh, and leave feeling radiant. Trusted by loyal patrons across Islamabad for top-tier beauty care.
            </p>
            <div class="grid grid-cols-2 gap-4 pt-4">
              <div class="flex items-start gap-3">
                <div class="p-2 rounded-xl bg-rose-50 text-rose-600 mt-1">
                  <UIcon name="i-lucide-check-circle-2" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-semibold text-gray-900 text-sm">Expert Stylists</h4>
                  <p class="text-xs text-gray-500 mt-0.5">Professional consultations & customized care.</p>
                </div>
              </div>
              <div class="flex items-start gap-3">
                <div class="p-2 rounded-xl bg-rose-50 text-rose-600 mt-1">
                  <UIcon name="i-lucide-check-circle-2" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-semibold text-gray-900 text-sm">Quality Products</h4>
                  <p class="text-xs text-gray-500 mt-0.5">Premium hair & skin care products.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services / Offerings Section -->
    <section id="services" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
            Our Offerings
          </div>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
            Specialized Beauty & Spa Services
          </h2>
          <p class="text-gray-600">
            Discover our comprehensive selection of salon and spa treatments designed to pamper and refresh you.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <!-- Service Card 1 -->
          <div class="bg-white rounded-3xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow flex flex-col justify-between">
            <div>
              <div class="w-12 h-12 rounded-2xl bg-rose-50 flex items-center justify-center text-rose-600 mb-6">
                <UIcon name="i-lucide-scissors" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-gray-900 mb-2">Hair Styling & Treatments</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-6">
                Professional haircuts, signature blow-dries, root touch-ups, expert hair coloring, and nourishing hair botox treatments by experienced stylists.
              </p>
            </div>
            <a :href="`tel:${business.phone}`" class="inline-flex items-center text-sm font-semibold text-rose-600 hover:text-rose-700">
              Book Hair Session <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
            </a>
          </div>

          <!-- Service Card 2 -->
          <div class="bg-white rounded-3xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow flex flex-col justify-between">
            <div>
              <div class="w-12 h-12 rounded-2xl bg-rose-50 flex items-center justify-center text-rose-600 mb-6">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-gray-900 mb-2">Makeup & Occasions</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-6">
                Stunning makeup applications for events, bridals, valimas, and mehendis, crafted by expert makeup artists to accentuate your natural beauty.
              </p>
            </div>
            <a :href="`tel:${business.phone}`" class="inline-flex items-center text-sm font-semibold text-rose-600 hover:text-rose-700">
              Inquire for Events <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
            </a>
          </div>

          <!-- Service Card 3 -->
          <div class="bg-white rounded-3xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow flex flex-col justify-between">
            <div>
              <div class="w-12 h-12 rounded-2xl bg-rose-50 flex items-center justify-center text-rose-600 mb-6">
                <UIcon name="i-lucide-heart" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-gray-900 mb-2">Facials & Skin Care</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-6">
                Deeply relaxing facials and soothing skin massages designed to cleanse, rejuvenate, and restore your skin's natural glow.
              </p>
            </div>
            <a :href="`tel:${business.phone}`" class="inline-flex items-center text-sm font-semibold text-rose-600 hover:text-rose-700">
              Schedule Facial <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
            </a>
          </div>

          <!-- Service Card 4 -->
          <div class="bg-white rounded-3xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow flex flex-col justify-between">
            <div>
              <div class="w-12 h-12 rounded-2xl bg-rose-50 flex items-center justify-center text-rose-600 mb-6">
                <UIcon name="i-lucide-hand-metal" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-gray-900 mb-2">Manicure & Pedicure</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-6">
                Pamper your hands and feet with our dedicated mani-pedi treatments, complete with nail care, polish options, and attentive care.
              </p>
            </div>
            <a :href="`tel:${business.phone}`" class="inline-flex items-center text-sm font-semibold text-rose-600 hover:text-rose-700">
              Book Mani-Pedi <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
            </a>
          </div>

          <!-- Service Card 5 -->
          <div class="bg-white rounded-3xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow flex flex-col justify-between">
            <div>
              <div class="w-12 h-12 rounded-2xl bg-rose-50 flex items-center justify-center text-rose-600 mb-6">
                <UIcon name="i-lucide-smile" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-gray-900 mb-2">Relaxation & Massage</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-6">
                Unwind from daily stress with professional therapeutic massage services delivered in a peaceful, welcoming environment.
              </p>
            </div>
            <a :href="`tel:${business.phone}`" class="inline-flex items-center text-sm font-semibold text-rose-600 hover:text-rose-700">
              Book Relaxation <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
            </a>
          </div>

          <!-- Service Card 6 -->
          <div class="bg-white rounded-3xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow flex flex-col justify-between">
            <div>
              <div class="w-12 h-12 rounded-2xl bg-rose-50 flex items-center justify-center text-rose-600 mb-6">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-gray-900 mb-2">Personalized Consultations</h3>
              <p class="text-gray-600 text-sm leading-relaxed mb-6">
                Consult with our experienced stylists and beauticians to determine the perfect treatments suited to your hair type and skincare needs.
              </p>
            </div>
            <a :href="`tel:${business.phone}`" class="inline-flex items-center text-sm font-semibold text-rose-600 hover:text-rose-700">
              Call to Consult <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us -->
    <section class="py-20 lg:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
              Why Choose Geroz
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Dedicated to Excellence & Client Satisfaction
            </h2>
            <p class="text-gray-600 leading-relaxed">
              With hundreds of 5-star reviews and a legacy of trusted beauty care originating from our esteemed military base beginnings to our prime location in F-11 Markaz, Geroz Salon is committed to delivering exceptional salon experiences.
            </p>
            <div class="space-y-4 pt-2">
              <div class="flex items-start gap-4">
                <div class="w-8 h-8 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <div>
                  <h4 class="font-semibold text-gray-900">Expert Team of Specialists</h4>
                  <p class="text-sm text-gray-500">Skilled professionals in hair styling, coloring, makeup, and skincare.</p>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <div class="w-8 h-8 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <div>
                  <h4 class="font-semibold text-gray-900">Prime Islamabad Location</h4>
                  <p class="text-sm text-gray-500">Conveniently situated in F-11 Markaz with easy access and ample parking.</p>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <div class="w-8 h-8 rounded-full bg-rose-50 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-check" class="w-4 h-4" />
                </div>
                <div>
                  <h4 class="font-semibold text-gray-900">Warm & Welcoming Atmosphere</h4>
                  <p class="text-sm text-gray-500">Designed for your utmost comfort and relaxation during every visit.</p>
                </div>
              </div>
            </div>
          </div>
          <div class="lg:col-span-6">
            <div class="bg-rose-50/60 p-8 sm:p-10 rounded-3xl border border-rose-100 space-y-6">
              <h3 class="font-serif text-2xl font-bold text-gray-900">Ready for a Transformation?</h3>
              <p class="text-gray-600 text-sm leading-relaxed">
                Book your appointment today and let our experienced team give you the look you desire. Contact us directly via phone or visit our salon in F-11 Markaz.
              </p>
              <div class="pt-2">
                <a :href="`tel:${business.phone}`" class="inline-flex items-center justify-center w-full px-6 py-4 text-base font-medium text-white bg-rose-600 hover:bg-rose-700 rounded-full shadow-md transition-all">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call Now: {{ business.phone }}
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Customer Reviews / Testimonials -->
    <section id="reviews" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
            Testimonials
          </div>
          <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
            Loved By Our Clients
          </h2>
          <p class="text-gray-600">
            Read authentic reviews from clients who have experienced our services in Islamabad.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="review in business.user_reviews" :key="review.review_id" class="bg-white rounded-3xl p-8 shadow-sm border border-gray-100 flex flex-col justify-between">
            <div class="space-y-4">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <img :src="review.ProfilePicture" :alt="review.Name" class="w-10 h-10 rounded-full object-cover border border-gray-100" />
                  <div>
                    <h4 class="font-semibold text-gray-900 text-sm">{{ review.Name }}</h4>
                    <p class="text-xs text-gray-400">{{ review.When }}</p>
                  </div>
                </div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
              </div>
              <p class="text-gray-600 text-sm leading-relaxed line-clamp-6">
                "{{ review.Description }}"
              </p>
            </div>
            <div class="pt-6 mt-6 border-t border-gray-100 flex items-center justify-between text-xs text-gray-400">
              <span>Google Verified Review</span>
              <a :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-rose-600 hover:underline">View on Maps</a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Opening Hours & Location -->
    <section id="hours" class="py-20 lg:py-28 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
          <!-- Hours -->
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
              Schedule
            </div>
            <h2 class="font-serif text-3xl font-bold tracking-tight text-gray-900">
              Opening Hours
            </h2>
            <p class="text-gray-600 text-sm">
              We are open every day of the week to serve you at your convenience.
            </p>
            <div class="bg-gray-50 rounded-3xl p-6 sm:p-8 border border-gray-100 space-y-4">
              <div v-for="(hours, day) in business.open_hours" :key="day" class="flex items-center justify-between py-2 border-b border-gray-200/60 last:border-0">
                <span class="font-medium text-gray-900">{{ day }}</span>
                <span class="text-rose-600 font-medium">{{ hours.join(', ') }}</span>
              </div>
            </div>
          </div>

          <!-- Location & Contact -->
          <div id="contact" class="lg:col-span-6 space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold tracking-wide uppercase">
              Visit Us
            </div>
            <h2 class="font-serif text-3xl font-bold tracking-tight text-gray-900">
              Location & Contact
            </h2>
            <p class="text-gray-600 text-sm">
              Drop by our salon or reach out to book your appointment today.
            </p>
            
            <div class="bg-gray-50 rounded-3xl p-6 sm:p-8 border border-gray-100 space-y-6">
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-semibold text-gray-900">Address</h4>
                  <p class="text-sm text-gray-600 mt-1">{{ business.address }}</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0 mt-1">
                  <UIcon name="i-lucide-phone" class="w-5 h-5" />
                </div>
                <div>
                  <h4 class="font-semibold text-gray-900">Phone</h4>
                  <a :href="`tel:${business.phone}`" class="text-sm text-rose-600 hover:underline mt-1 block font-medium">{{ business.phone }}</a>
                </div>
              </div>

              <div class="pt-4 border-t border-gray-200/60 flex flex-col sm:flex-row gap-4">
                <a :href="`tel:${business.phone}`" class="inline-flex items-center justify-center px-6 py-3 text-sm font-medium text-white bg-rose-600 hover:bg-rose-700 rounded-full shadow-sm transition-all flex-1">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                  Call Now
                </a>
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3 text-sm font-medium text-gray-700 bg-white hover:bg-gray-50 border border-gray-200 rounded-full shadow-sm transition-all flex-1">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2 text-rose-600" />
                  Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-gray-800">
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-2">
              <div class="w-10 h-10 rounded-full bg-rose-600 flex items-center justify-center text-white font-bold text-lg">
                G
              </div>
              <span class="font-serif text-xl font-bold tracking-tight text-white">Geroz Salon</span>
            </div>
            <p class="text-gray-400 text-sm leading-relaxed max-w-sm">
              Your premier beauty salon and spa destination in F-11 Markaz, Islamabad. Dedicated to delivering exceptional hair styling, makeup, and relaxation care.
            </p>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h4 class="font-semibold text-white text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm text-gray-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h4 class="font-semibold text-white text-sm uppercase tracking-wider">Contact Info</h4>
            <p class="text-sm text-gray-400 leading-relaxed">
              {{ business.address }}
            </p>
            <p class="text-sm text-rose-400 font-medium">
              <a :href="`tel:${business.phone}`">{{ business.phone }}</a>
            </p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} Geroz Salon. All rights reserved.</p>
          <p>Beauty Salon & Spa in Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const mobileMenuOpen = ref(false)

const business = {
  longitude: 72.98631209999999,
  input_id: "737f5e7b-5f04-456c-b76d-62a94f1809de",
  link: "https://www.google.com/maps/place/Geroz+Salon/data=!4m7!3m6!1s0x38df95f8cbdd560d:0x58bf8417b31ed991!8m2!3d33.68397!4d72.9863121!16s%2Fg%2F11crzlxm2p!19sChIJDVbdy_iV3zgRkdkesxeEv1g?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  title: "Geroz Salon",
  category: "Beauty salon",
  address: "Geeros Salon and Spa, F-11 Markaz F 11 Markaz F-11, Islamabad, Pakistan",
  open_hours: {
    "Monday": ["10 AM–8 PM"],
    "Tuesday": ["10 AM–8 PM"],
    "Wednesday": ["10 AM–8 PM"],
    "Thursday": ["10 AM–8 PM"],
    "Friday": ["10 AM–8 PM"],
    "Saturday": ["10 AM–8 PM"],
    "Sunday": ["10 AM–8 PM"]
  },
  phone: "+92 323 5890600",
  review_count: 725,
  review_rating: 4.4,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfJlCngayof9kmdesflk7phWdWm25NfBK_9fz67miQWi9xMxrdfo5-xw2sU65gx5XEFlT25Wqt-Z1JOYoXssQsgh6NChw4dXuBSVX6unoUpqBRNoSobti2w7AQFnhm7fZ7_m2Sg=w426-h240-k-no",
  user_reviews: [
    {
      Name: "s j",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKGaICeQiyctDZLx5Pl3qsj4PSX5hT9CGO9iCzJLRsf34MqWQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Came for multiple services few months back and absolutely worth it! Saima was so professional and advised me on my hair color for root touch up and hair botox treatment. The haircut I got from Saima was perfect 💯 and I am so happy with my hair botox treatment. The others were so great too Nauman, Trinza. Esha gave a very relaxing facial and massage. The two girls on Mani pedi were great. Geroz will always be my trusted choice :)",
      When: "2 weeks ago",
      author_url: "https://www.google.com/maps/contrib/107188431538987158806/reviews?hl=en-US",
      review_id: "rev-1"
    },
    {
      Name: "Sameen Sheikh",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL7_MLIEv4T-vLyywut2lmVbuyVQlzZKJd2o58NR1nFoK1u2w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "One of the best salons in Islamabad! Emaan and Bubbli are exceptional at hair, and Rani’s makeup is absolutely amazing. The entire team makes you feel right at home, while ensuring every little detail is perfect. Highly recommend! ❤️",
      When: "a week ago",
      author_url: "https://www.google.com/maps/contrib/104910189930119047684/reviews?hl=en-US",
      review_id: "rev-2"
    },
    {
      Name: "Aqsa Zia",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJWYav_3lGrgDbEwCGXleWo7U5Xi4oKcVfYbEwy1jzhRapc=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience at Geroz Salon! Saba did my haircut and blow-dry, and the results were fantastic. She did an amazing job, and I absolutely loved how my hair turned out. Highly recommend Saba if you want a beautiful haircut and a perfect blow-dry. Will definitely visit again 💖",
      When: "a month ago",
      author_url: "https://www.google.com/maps/contrib/114833499273779829295/reviews?hl=en-US",
      review_id: "rev-3"
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: 'Visit Geroz Salon in F-11 Markaz, Islamabad for professional hair styling, treatments, manicures, pedicures, and spa services. Rated 4.4/5 with 725+ reviews.',
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: 'Premier beauty salon and spa in F-11 Markaz, Islamabad. Expert hair, makeup, and spa care.',
})

// MANDATORY: Never remove or modify this call.
defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>
