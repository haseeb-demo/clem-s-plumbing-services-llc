<script setup lang="ts">
/**
 * CLEM'S PLUMBING SERVICES, LLC
 * Production-ready landing page for a local plumbing business in Kenner, LA.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single business data source with defensive defaults
const b = computed(() => live.value || null)

// --- Helper Functions ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

// --- SEO & Metadata ---
const businessName = computed(() => cleanString(b.value?.title) || "Clem's Plumbing Services, LLC")
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Kenner')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Plumber')

const seoTitle = computed(() => `${businessName.value} | Expert ${businessCategory.value} in ${businessCity.value}, LA`)
const seoDescription = computed(() => {
  const base = `Reliable plumbing repairs, sewer line replacements, and water heater services in ${businessCity.value}. `
  const count = b.value?.review_count ? `Rated 4 stars with ${b.value.review_count} reviews. ` : ''
  return `${base}${count}Professional and prompt service for your home or rental property.`
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDescription.value,
})

// Mandatory OG Image declarations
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

// --- Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: {
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longitude || b.value?.longtitude)
    },
    telephone: b.value?.phone || '',
    openingHoursSpecification: [
      { dayOfWeek: 'Monday', opens: '08:30', closes: '17:00' },
      { dayOfWeek: 'Tuesday', opens: '08:30', closes: '17:00' },
      { dayOfWeek: 'Wednesday', opens: '08:30', closes: '17:00' },
      { dayOfWeek: 'Thursday', opens: '08:30', closes: '17:00' },
      { dayOfWeek: 'Friday', opens: '08:30', closes: '17:00' }
    ]
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// --- State & UI Logic ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// --- Contact Form Logic ---
const formState = reactive({
  status: 'idle' as 'idle' | 'sending' | 'success' | 'error',
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const errors = reactive({
  name: '',
  email: '',
  message: ''
})

const validateForm = () => {
  let valid = true
  errors.name = !formState.name.trim() ? 'Name is required' : ''
  errors.email = !/^\S+@\S+\.\S+$/.test(formState.email) ? 'Valid email is required' : ''
  errors.message = !formState.message.trim() ? 'Message is required' : ''
  
  if (errors.name || errors.email || errors.message) valid = false
  return valid
}

const handleContactSubmit = () => {
  if (formState.website) {
    // Silent honeypot fail
    formState.status = 'success'
    return
  }

  if (!validateForm()) return

  formState.status = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${formState.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${formState.name}\n` +
    `Email: ${formState.email}\n` +
    `Phone: ${formState.phone || 'Not provided'}\n\n` +
    `Message:\n${formState.message}`
  )
  
  const recipient = b.value?.emails?.[0] || 'clemsplumbing@gmail.com' // Fallback if no email in JSON
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formState.status = 'success'
}

// --- Images ---
const heroImage = "https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&q=80&w=1600" // Pro plumber hero
const stockRepair = "https://images.unsplash.com/photo-1504328345606-18bbc8c9d7d1?auto=format&fit=crop&q=80&w=800"
const stockSewer = "https://images.unsplash.com/photo-1621905235858-f30a2b4bb73a?auto=format&fit=crop&q=80&w=800"

const galleryImages = computed(() => {
  const imgs = safeArray<{ image: string }>(b.value?.images).map(i => i.image)
  // Deduplicate and filter out small thumbnails if possible
  return [...new Set(imgs)].slice(0, 9)
})

// --- Reviews ---
const reviews = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list
    .filter(r => r.Description || r.text_original)
    .sort((a, b) => (b.Rating || 0) - (a.Rating || 0))
    .slice(0, 6)
})

// --- Dynamic Variables ---
const primaryAction = computed(() => {
  if (b.value?.phone) return { label: 'Call Now', href: `tel:${b.value.phone.replace(/\D/g, '')}` }
  return { label: 'Contact Us', href: '#contact' }
})

// Timezone Logic
const isOpenToday = computed(() => {
  if (!todayDay.value || !b.value?.open_hours) return null
  const hours = b.value.open_hours[todayDay.value]
  return hours && hours[0] !== 'Closed'
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100" 
       style="--brand: #1d4ed8; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 rounded-md shadow-lg border border-blue-200">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between" aria-label="Global">
        <div class="flex items-center gap-2">
          <div class="bg-(--brand) p-1.5 rounded-lg">
            <UIcon name="i-lucide-wrench" class="text-white size-5 shrink-0" />
          </div>
          <span class="text-lg font-bold tracking-tight text-(--brand-ink)">CLEM'S PLUMBING</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
             :href="`#${item.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ item }}
          </a>
          <UButton :href="primaryAction.href" 
                   color="primary" 
                   class="bg-(--brand) hover:bg-(--brand-dark) transition-all">
            {{ primaryAction.label }}
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <div class="md:hidden">
          <button @click="toggleMenu" 
                  class="p-2 rounded-md text-slate-600 hover:bg-slate-100 transition-colors"
                  :aria-expanded="isMenuOpen"
                  aria-controls="mobile-menu">
            <span class="sr-only">Open menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-150 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-100 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
               :href="`#${item.toLowerCase()}`" 
               @click="closeMenu"
               class="block px-3 py-3 rounded-md text-base font-medium text-slate-700 hover:bg-blue-50 hover:text-(--brand-ink)">
              {{ item }}
            </a>
            <div class="pt-4 px-3">
              <UButton :href="primaryAction.href" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">
                {{ primaryAction.label }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 py-20 lg:py-32 overflow-hidden">
        <img :src="heroImage" 
             alt="Professional plumbing service in progress"
             class="absolute inset-0 size-full object-cover opacity-30 select-none pointer-events-none"
             loading="eager"
             fetchpriority="high"
             referrerpolicy="no-referrer" />
        <div class="absolute inset-0 bg-linear-to-b from-slate-900/50 via-slate-900/80 to-slate-900"></div>
        
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center lg:text-left">
          <div class="max-w-2xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-500/10 border border-blue-400/20 text-blue-400 text-sm font-medium mb-6 animate-fade-in">
              <UIcon name="i-lucide-map-pin" class="size-4" />
              Serving Kenner & The New Orleans Area
            </div>
            <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight text-white mb-6 text-balance">
              Reliable Plumbing Repairs & Emergency Solutions
            </h1>
            <p class="text-lg sm:text-xl text-slate-300 mb-10 text-pretty leading-relaxed">
              Clem's Plumbing Services, LLC provides expert solutions for homeowners and property managers. From emergency rescues to complete sewer line replacements, we get the job done right.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
              <UButton :href="primaryAction.href" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) px-8 h-14 text-lg">
                {{ primaryAction.label }}
              </UButton>
              <UButton href="#services" variant="outline" size="xl" class="border-white/20 text-white hover:bg-white/10 px-8 h-14 text-lg">
                View Services
              </UButton>
            </div>

            <div v-if="b?.review_rating" class="mt-10 flex items-center justify-center lg:justify-start gap-4">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       :class="i <= Math.floor(b.review_rating) ? 'fill-current' : 'opacity-30'" 
                       class="size-5 shrink-0" />
              </div>
              <span class="text-white font-medium">{{ b.review_rating }} / 5</span>
              <span class="text-slate-400">Based on {{ b.review_count }} reviews</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="relative z-10 -mt-10 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <div v-for="stat in [
            { icon: 'i-lucide-award', label: 'Highly Rated', value: '4.0 Google Rating' },
            { icon: 'i-lucide-clock', label: 'Prompt Service', value: 'Same-Day Response' },
            { icon: 'i-lucide-credit-card', label: 'Easy Payments', value: 'All Major Cards' },
            { icon: 'i-lucide-home', label: 'Local Team', value: 'Kenner-Owned' }
          ]" :key="stat.label" class="bg-white p-6 rounded-xl shadow-md border border-slate-100 flex flex-col items-center text-center">
            <div class="bg-blue-50 p-3 rounded-full mb-4">
              <UIcon :name="stat.icon" class="size-6 text-(--brand)" />
            </div>
            <h3 class="text-sm font-semibold text-slate-500 uppercase tracking-wider mb-1">{{ stat.label }}</h3>
            <p class="text-lg font-bold text-slate-900">{{ stat.value }}</p>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="relative">
                <img :src="stockRepair" 
                     alt="Plumber fixing a pipe"
                     class="rounded-2xl shadow-2xl object-cover aspect-4/3"
                     loading="lazy" />
                <div class="absolute -bottom-6 -right-6 bg-(--brand) p-8 rounded-2xl hidden md:block">
                  <div class="text-4xl font-bold text-white mb-1">24+</div>
                  <div class="text-blue-100 text-sm font-medium uppercase tracking-widest">Happy Reviewers</div>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">The Local Expert</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-6 leading-tight">
                Your Trusted Neighbors for Comprehensive Plumbing
              </h3>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                Since established, Clem’s Plumbing Services, LLC has built a reputation in Kenner and New Orleans for being the team that "rescues" homeowners in a bind. We specialize in everything from quick residential fixes to complex commercial sewer line maintenance.
              </p>
              <div class="space-y-6">
                <div v-for="point in [
                  { t: 'Family-Oriented Care', d: 'We treat your home with the same respect we would our own, ensuring clean and efficient workmanship.' },
                  { t: 'Transparent Pricing', d: 'No hidden fees or surprise costs. We provide reasonable estimates backed by professional execution.' }
                ]" :key="point.t" class="flex gap-4">
                  <div class="bg-blue-50 size-10 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="text-(--brand) size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">{{ point.t }}</h4>
                    <p class="text-slate-500 leading-relaxed">{{ point.d }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-4">Complete Service Offerings</h2>
            <p class="text-lg text-slate-600">From emergency leak repairs to professional sewer line replacements, we provide the reliable service you deserve.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in [
              { title: 'Emergency Repairs', desc: 'Broken pipes, major leaks, or overflowing drains? We respond quickly to minimize damage to your property.', icon: 'i-lucide-zap' },
              { title: 'Sewer Line Replacement', desc: 'Expert sewer line replacement services. We handle the excavation and reconnection with professional precision.', icon: 'i-lucide-database' },
              { title: 'Water Heaters', desc: 'Reliable hot water is a necessity. We install, repair, and maintain tank and tankless water heating systems.', icon: 'i-lucide-thermometer-sun' },
              { title: 'Faucet & Fixture Repair', desc: 'Upgrading your kitchen or fixing a leaky bathroom faucet? We handle all fixture installations and repairs.', icon: 'i-lucide-droplets' },
              { title: 'Plumbing Maintenance', desc: 'Preventive care to avoid costly future repairs. Regular inspections for homes and rental properties.', icon: 'i-lucide-shield-check' },
              { title: 'Sewer & Drain Cleaning', desc: 'Professional line clearing to restore proper flow and prevent health hazards from sewage backups.', icon: 'i-lucide-layers' }
            ]" :key="service.title" class="bg-white p-8 rounded-2xl border border-slate-100 shadow-xs hover:shadow-lg transition-all group">
              <div class="bg-slate-50 size-14 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon :name="service.icon" class="size-8 text-(--brand) group-hover:text-white" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h4>
              <p class="text-slate-500 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-12">
            <div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-2">Service Gallery</h2>
              <p class="text-lg text-slate-600">A look at our local presence and client-submitted photos.</p>
            </div>
            <UButton :href="b?.link || '#'" target="_blank" variant="link" color="primary" class="text-(--brand) font-bold text-lg p-0">
              View on Google Maps <UIcon name="i-lucide-external-link" class="ml-2 size-5" />
            </UButton>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="overflow-hidden rounded-xl aspect-square bg-slate-100 group">
              <img :src="img" 
                   :alt="`Gallery image ${idx + 1}`"
                   class="size-full object-cover transition-transform duration-500 group-hover:scale-110"
                   loading="lazy"
                   referrerpolicy="no-referrer" />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row items-center justify-between gap-12 mb-16">
            <div class="text-center lg:text-left">
              <h2 class="text-3xl sm:text-4xl font-extrabold mb-4">Highly Recommended Locally</h2>
              <p class="text-slate-400 text-lg max-w-xl">
                We take pride in our work. Here is what your neighbors in Kenner and the Greater New Orleans area are saying about our plumbing services.
              </p>
            </div>
            <div class="bg-white/5 border border-white/10 p-8 rounded-2xl text-center">
              <div class="text-5xl font-bold mb-2">{{ b?.review_rating || '4.0' }}</div>
              <div class="flex justify-center text-yellow-400 mb-2">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <div class="text-slate-400 font-medium tracking-wide uppercase text-sm">Based on {{ b?.review_count || 24 }} Reviews</div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" 
                 class="bg-white/5 border border-white/10 p-8 rounded-2xl flex flex-col">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" 
                          class="border-2 border-white/10" />
                <div>
                  <h4 class="font-bold text-white">{{ review.Name || 'Verified Customer' }}</h4>
                  <div class="flex text-yellow-400 text-xs">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= (review.Rating || 5) ? 'fill-current' : 'opacity-20'" class="size-3" />
                  </div>
                </div>
              </div>
              <blockquote class="text-slate-300 italic mb-6 flex-grow leading-relaxed">
                "{{ review.Description || review.text_original }}"
              </blockquote>
              <div class="pt-6 border-t border-white/5 text-xs text-slate-500 flex justify-between items-center">
                <span>{{ review.When || 'Recently' }}</span>
                <span class="bg-white/5 px-2 py-1 rounded">Google Review</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-linear-to-r from-blue-600 to-blue-800 rounded-3xl overflow-hidden shadow-2xl">
            <div class="grid lg:grid-cols-2">
              <div class="p-12 lg:p-20 text-white">
                <h2 class="text-3xl sm:text-4xl font-extrabold mb-8">Why Kenner Residents Choose Clem’s Plumbing</h2>
                <div class="space-y-8">
                  <div v-for="benefit in [
                    { t: 'Short Notice Rescues', d: 'Our clients mention our ability to help out instantly when you’re in a plumbing bind.' },
                    { t: 'Professional Office Staff', d: 'From the first call, our team is pleasant, knowledgeable, and ready to help.' },
                    { t: 'Urgency & Reliability', d: 'We respond with a sense of urgency because we know plumbing issues can’t wait.' }
                  ]" :key="benefit.t" class="flex gap-4">
                    <div class="bg-white/10 size-12 rounded-full flex items-center justify-center shrink-0 border border-white/20">
                      <UIcon name="i-lucide-star" class="size-6 text-blue-200" />
                    </div>
                    <div>
                      <h4 class="text-xl font-bold mb-2">{{ benefit.t }}</h4>
                      <p class="text-blue-100/80 leading-relaxed">{{ benefit.d }}</p>
                    </div>
                  </div>
                </div>
              </div>
              <div class="hidden lg:block relative">
                <img src="https://images.unsplash.com/photo-1542013936693-884638332954?auto=format&fit=crop&q=80&w=800" 
                     alt="Clean professional kitchen plumbing" 
                     class="absolute inset-0 size-full object-cover" />
                <div class="absolute inset-0 bg-blue-900/20"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Details -->
            <div>
              <h2 class="text-3xl font-extrabold text-slate-900 mb-8">Visit or Contact Us</h2>
              
              <div class="space-y-8">
                <!-- Address -->
                <div class="flex gap-6">
                  <div class="bg-white p-4 rounded-xl shadow-sm border border-slate-100 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-1">Our Location</h4>
                    <p class="text-slate-600 leading-relaxed">
                      {{ b?.address || '1219 Oxley St, Kenner, LA 70062' }}<br />
                      Kenner, Louisiana 70062
                    </p>
                    <UButton :href="b?.link || `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" 
                             target="_blank" variant="link" class="p-0 text-(--brand) font-bold mt-2">
                      Get Directions <UIcon name="i-lucide-arrow-right" class="ml-1 size-4" />
                    </UButton>
                  </div>
                </div>

                <!-- Hours -->
                <div class="flex gap-6">
                  <div class="bg-white p-4 rounded-xl shadow-sm border border-slate-100 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-8 text-(--brand)" />
                  </div>
                  <div class="w-full">
                    <h4 class="text-lg font-bold text-slate-900 mb-4">Business Hours</h4>
                    <div class="space-y-2">
                      <div v-for="(range, day) in (b?.open_hours || {})" :key="day" 
                           class="flex justify-between items-center py-2 border-b border-slate-200 last:border-0"
                           :class="{ 'font-bold text-(--brand-ink)': day === todayDay }">
                        <span class="text-sm font-medium">{{ day }}</span>
                        <div class="text-right">
                          <span v-for="time in range" :key="time" class="text-sm text-slate-600 block" :class="{ 'text-(--brand-ink)': day === todayDay }">
                            {{ time }}
                          </span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map -->
            <div class="h-full min-h-[400px] bg-slate-200 rounded-3xl overflow-hidden shadow-lg relative border border-slate-200">
              <iframe
                v-if="safeNumber(b?.latitude) && safeNumber(b?.longitude || b?.longtitude)"
                class="absolute inset-0 size-full grayscale"
                frameborder="0"
                scrolling="no"
                marginheight="0"
                marginwidth="0"
                loading="lazy"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&hl=en&z=15&output=embed`"
              ></iframe>
              <div v-else class="absolute inset-0 flex items-center justify-center p-8 text-center bg-slate-100">
                <div>
                  <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4 mx-auto" />
                  <p class="text-slate-500 font-medium">Map currently unavailable</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-extrabold text-slate-900 text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="faq in [
              { q: 'What areas do you serve?', a: 'We primarily serve Kenner, Louisiana, and the surrounding New Orleans metropolitan area.' },
              { q: 'Do you handle emergency plumbing?', a: 'Yes, we are known for our sense of urgency and have "rescued" many local homeowners on short notice with plumbing emergencies.' },
              { q: 'What payment methods do you accept?', a: 'We accept major credit cards, including MasterCard, as well as standard payment methods for all plumbing services.' },
              { q: 'Do you offer sewer line replacement?', a: 'Absolutely. We provide comprehensive estimates and expert workmanship for both residential and commercial sewer line replacements.' },
              { q: 'Are you open on weekends?', a: 'Our standard office hours are Monday through Friday, 8:30 AM to 5:00 PM. Please call us to verify any emergency availability outside these hours.' }
            ]" :key="faq.q" class="group border border-slate-200 rounded-xl overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer bg-white hover:bg-slate-50 list-none font-bold text-slate-900 transition-colors">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-100">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-5 gap-12">
            <div class="lg:col-span-2">
              <h2 class="text-3xl font-extrabold text-slate-900 mb-6">Send an Enquiry</h2>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                Need a plumber? Use the form to reach our office directly. We'll review your details and get back to you during our standard business hours.
              </p>
              
              <div class="space-y-6">
                <div v-if="b?.phone" class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-blue-100 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-400 uppercase tracking-widest">Call Directly</div>
                    <a :href="`tel:${b.phone}`" class="text-xl font-bold text-slate-900 hover:text-(--brand) transition-colors">{{ b.phone }}</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-3 bg-white p-8 sm:p-12 rounded-3xl shadow-xl border border-slate-100">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div v-if="formState.status === 'success'" class="p-6 bg-green-50 text-green-800 rounded-2xl border border-green-200 animate-fade-in" aria-live="polite">
                  <h4 class="font-bold text-lg mb-2">Almost there!</h4>
                  <p class="mb-4">Your default email application should have opened with your message. If it didn't, please email us directly at <strong>clemsplumbing@gmail.com</strong>.</p>
                  <UButton @click="formState.status = 'idle'" variant="soft" color="green">Send Another</UButton>
                </div>

                <div v-else class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="formState.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="space-y-2">
                    <label for="form-name" class="block text-sm font-bold text-slate-700">Full Name *</label>
                    <input v-model="formState.name" id="form-name" type="text" required maxlength="100"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                           :class="{ 'border-red-500': errors.name }" />
                    <p v-if="errors.name" class="text-xs text-red-600 font-medium">{{ errors.name }}</p>
                  </div>

                  <div class="space-y-2">
                    <label for="form-email" class="block text-sm font-bold text-slate-700">Email Address *</label>
                    <input v-model="formState.email" id="form-email" type="email" required maxlength="254"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                           :class="{ 'border-red-500': errors.email }" />
                    <p v-if="errors.email" class="text-xs text-red-600 font-medium">{{ errors.email }}</p>
                  </div>

                  <div class="sm:col-span-2 space-y-2">
                    <label for="form-phone" class="block text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input v-model="formState.phone" id="form-phone" type="tel" maxlength="30"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all" />
                  </div>

                  <div class="sm:col-span-2 space-y-2">
                    <label for="form-message" class="block text-sm font-bold text-slate-700">How can we help? *</label>
                    <textarea v-model="formState.message" id="form-message" rows="4" required maxlength="2000"
                              class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                              :class="{ 'border-red-500': errors.message }"></textarea>
                    <p v-if="errors.message" class="text-xs text-red-600 font-medium">{{ errors.message }}</p>
                  </div>

                  <div class="sm:col-span-2 pt-2">
                    <UButton type="submit" size="xl" block :loading="formState.status === 'sending'"
                             class="bg-(--brand) hover:bg-(--brand-dark) h-14 rounded-xl text-lg font-bold">
                      Open Email App
                    </UButton>
                    <p class="text-xs text-slate-400 text-center mt-4">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 pt-20 pb-12 text-white border-t border-white/5">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="bg-(--brand) p-1.5 rounded-lg">
                <UIcon name="i-lucide-wrench" class="text-white size-5" />
              </div>
              <span class="text-xl font-bold tracking-tight">CLEM'S PLUMBING</span>
            </div>
            <p class="text-slate-400 text-lg max-w-md leading-relaxed mb-8 text-pretty">
              A dedicated team of plumbing specialists serving Kenner, Louisiana. We combine professional expertise with prompt, reliable customer care for every plumbing rescue.
            </p>
            <div v-if="b?.phone" class="flex items-center gap-2 text-slate-300">
              <UIcon name="i-lucide-phone" class="size-5 text-blue-400" />
              <a :href="`tel:${b.phone}`" class="font-bold hover:text-white transition-colors">{{ b.phone }}</a>
            </div>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase tracking-widest text-sm text-slate-500">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="text-slate-300 hover:text-white transition-colors">{{ link }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase tracking-widest text-sm text-slate-500">Office Location</h4>
            <p class="text-slate-300 mb-2">{{ b?.address || '1219 Oxley St' }}</p>
            <p class="text-slate-300 mb-6">Kenner, Louisiana 70062</p>
            <div class="flex text-yellow-400 mb-2">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
            </div>
            <p class="text-xs text-slate-500">4.0 Star Local Business</p>
          </div>
        </div>

        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-500 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Profile</a>
            <a href="#contact" class="hover:text-white transition-colors">Privacy Policy</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="b?.phone" class="md:hidden fixed bottom-4 left-4 right-4 z-40 animate-slide-up">
      <div class="bg-white rounded-2xl shadow-2xl border border-slate-100 flex items-center overflow-hidden h-14">
        <a :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 h-full font-bold text-(--brand-ink) bg-blue-50">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Us
        </a>
        <div class="w-px h-8 bg-slate-200"></div>
        <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" 
           target="_blank" class="flex-1 flex items-center justify-center gap-2 h-full font-bold text-(--brand-ink)">
          <UIcon name="i-lucide-map" class="size-5" />
          Directions
        </a>
      </div>
    </div>

  </div>
</template>

<style>
@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes slide-up {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fade-in 0.6s ease-out forwards;
}

.animate-slide-up {
  animation: slide-up 0.5s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

/* Custom aspect ratio fallback if needed */
.aspect-4\/3 {
  aspect-ratio: 4 / 3;
}
</style>

</template>
