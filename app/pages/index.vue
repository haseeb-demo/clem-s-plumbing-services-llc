<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value && typeof rawData.value === 'object' ? rawData.value : {}))

// Mandatory Open Graph Image declarations
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Helper functions for data cleaning and safety
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

// SEO Meta
const businessTitle = computed(() => cleanString(b.value?.title) || "Clem's Plumbing Services, LLC")
const businessCategory = computed(() => cleanString(b.value?.category) || 'Plumber')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Kenner')
const businessState = computed(() => cleanString(b.value?.complete_address?.state) || 'LA')

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}, ${businessState.value}`,
  description: `Professional plumbing repair services in ${businessCity.value}, ${businessState.value}. Trusted local plumbing experts with prompt service and experienced technicians.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value}`,
  ogDescription: `Reliable plumbing repairs, maintenance, and expert service in ${businessCity.value}, ${businessState.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: businessTitle.value,
  twitterDescription: `Professional plumbing services in ${businessCity.value}, ${businessState.value}.`
})

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    image: cleanString(b.value?.thumbnail) || undefined,
    telephone: cleanString(b.value?.phone) || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || '1219 Oxley St',
      addressLocality: businessCity.value,
      addressRegion: businessState.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '70062',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'US'
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: Number(b.value.latitude),
      longitude: Number(b.value.longitude)
    } : undefined,
    priceRange: '$$',
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'],
        opens: '08:30',
        closes: '17:00'
      }
    ]
  }),
  defineFAQPage({
    mainEntity: [
      {
        '@type': 'Question',
        name: 'What are your business hours?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: 'We are open Monday through Friday from 8:30 AM to 5:00 PM. We are closed on Saturdays and Sundays.'
        }
      },
      {
        '@type': 'Question',
        name: 'Where are you located?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: `Our office is located at ${cleanString(b.value?.address) || '1219 Oxley St, Kenner, LA 70062'}.`
        }
      },
      {
        '@type': 'Question',
        name: 'What payment methods do you accept?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: 'We accept major credit cards including MasterCard for your convenience.'
        }
      },
      {
        '@type': 'Question',
        name: 'What plumbing services do you provide?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: 'We specialize in residential repair services, plumbing maintenance, fixture replacements, and emergency plumbing solutions.'
        }
      }
    ]
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Active Day detection for Opening Hours
const currentDayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDayName.value = days[new Date().getDay()]
})

// Contact Form State & Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

const handleContactSubmit = () => {
  formErrorMessage.value = ''
  
  if (form.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  const cleanName = cleanString(form.name)
  const cleanEmail = cleanString(form.email)
  const cleanMessage = cleanString(form.message)

  if (!cleanName || !cleanEmail || !cleanMessage) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(cleanEmail)) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = safeArray(b.value?.emails)[0] || 'service@clemsplumbing.example.com'
  const subject = `Enquiry from ${cleanName} via website`
  const body = `Name: ${cleanName}\nEmail: ${cleanEmail}\nPhone: ${cleanString(form.phone) || 'Not provided'}\n\nMessage:\n${cleanMessage}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipientEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open your email client. Please contact us directly by phone.'
  }
}

// Computed Gallery Images
const galleryImages = computed(() => {
  const imgs = safeArray(b.value?.images)
  const valid = imgs.map((img: any) => cleanString(img?.image)).filter(Boolean)
  if (valid.length > 0) return valid
  const thumb = cleanString(b.value?.thumbnail)
  return thumb ? [thumb] : []
})

// Computed Reviews
const validReviews = computed(() => {
  const reviews = safeArray(b.value?.user_reviews)
  return reviews.filter((r: any) => {
    const text = cleanString(r?.text_original || r?.Description)
    return Boolean(text)
  }).slice(0, 6)
})

// Rating Distribution
const ratingDist = computed(() => {
  const dist = b.value?.reviews_per_rating || {}
  const total = Number(b.value?.review_count) || 1
  return {
    '5': Number(dist['5'] || 17),
    '4': Number(dist['4'] || 1),
    '3': Number(dist['3'] || 0),
    '2': Number(dist['2'] || 1),
    '1': Number(dist['1'] || 5),
    total
  }
})
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans selection:bg-blue-600 selection:text-white relative [--brand:#2563eb] [--brand-dark:#1d4ed8] [--brand-soft:#eff6ff] [--brand-ink:#1e40af]">
    <!-- Skip to content link for accessibility -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-blue-700">
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl shadow-xs transition group-hover:scale-105">
            <UIcon name="i-lucide-wrench" class="size-5" />
          </div>
          <div>
            <span class="font-bold text-lg sm:text-xl tracking-tight text-slate-900 block leading-tight">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 font-medium">Licensed Plumbing Experts</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition">About</a>
          <a href="#services" class="hover:text-(--brand) transition">Services</a>
          <a href="#why-us" class="hover:text-(--brand) transition">Why Us</a>
          <a href="#reviews" class="hover:text-(--brand) transition">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a
            v-if="b?.phone"
            :href="`tel:${b.phone}`"
            class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-(--brand) transition py-2 px-3 rounded-lg hover:bg-slate-100"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton
            to="#contact"
            color="primary"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-xl shadow-xs transition"
          >
            Get in Touch
          </UButton>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-blue-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <nav class="flex flex-col space-y-2">
          <a
            href="#about"
            class="px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            About
          </a>
          <a
            href="#services"
            class="px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Services
          </a>
          <a
            href="#why-us"
            class="px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Why Us
          </a>
          <a
            href="#reviews"
            class="px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Reviews
          </a>
          <a
            href="#location"
            class="px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            Location
          </a>
          <a
            href="#faq"
            class="px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
            @click="closeMobileMenu"
          >
            FAQ
          </a>
        </nav>
        <div class="pt-3 border-t border-slate-100 flex flex-col gap-3">
          <a
            v-if="b?.phone"
            :href="`tel:${b.phone}`"
            class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl border border-slate-200 font-semibold text-slate-800 bg-slate-50"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton
            to="#contact"
            class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl"
            @click="closeMobileMenu"
          >
            Get in Touch
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32 bg-linear-to-b from-blue-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-semibold shadow-xs">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Trusted Local {{ businessCategory }} in {{ businessCity }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 text-balance leading-tight">
                Professional Plumbing Repairs & Service
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Prompt response, reliable residential plumbing solutions, maintenance, and expert repairs throughout {{ businessCity }} and surrounding areas.
              </p>

              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton
                  to="#contact"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-md transition transform hover:-translate-y-0.5"
                >
                  Request Service Now
                </UButton>
                <a
                  v-if="b?.phone"
                  :href="`tel:${b.phone}`"
                  class="inline-flex items-center gap-3 px-6 py-4 rounded-xl border-2 border-slate-200 font-semibold text-slate-800 hover:border-blue-600 hover:text-(--brand) transition bg-white"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 text-(--brand)" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>

              <!-- Rating badge -->
              <div v-if="b?.review_rating" class="pt-4 flex items-center justify-center lg:justify-start gap-3 text-sm text-slate-600 font-medium">
                <div class="flex items-center text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-500" />
                  </template>
                </div>
                <span><strong>{{ b.review_rating }}.0</strong> rating based on <strong>{{ b.review_count || 24 }}</strong> customer reviews</span>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-3xl bg-blue-100/50 filter blur-xl -z-10"></div>
                <div class="rounded-3xl overflow-hidden shadow-2xl border border-slate-200 bg-white aspect-4/3 relative">
                  <img
                    :src="galleryImages[0] || 'https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&w=800&q=80'"
                    alt="Professional plumbing services equipment and tools"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div class="absolute inset-0 bg-linear-to-t from-slate-950/60 via-transparent to-transparent flex items-end p-6">
                    <div class="text-white">
                      <p class="font-bold text-lg">{{ businessTitle }}</p>
                      <p class="text-xs text-slate-200">Expert Residential & Commercial Plumbing</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-slate-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="inline-flex p-2.5 rounded-xl bg-blue-50 text-(--brand) mb-1">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="font-bold text-slate-900">Location</h3>
              <p class="text-sm text-slate-600">{{ businessCity }}, {{ businessState }}</p>
            </div>
            <div class="space-y-1">
              <div class="inline-flex p-2.5 rounded-xl bg-blue-50 text-(--brand) mb-1">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="font-bold text-slate-900">Working Hours</h3>
              <p class="text-sm text-slate-600">Mon - Fri: 8:30 AM - 5 PM</p>
            </div>
            <div class="space-y-1">
              <div class="inline-flex p-2.5 rounded-xl bg-blue-50 text-(--brand) mb-1">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="font-bold text-slate-900">Payment Methods</h3>
              <p class="text-sm text-slate-600">Credit Cards (MasterCard)</p>
            </div>
            <div class="space-y-1">
              <div class="inline-flex p-2.5 rounded-xl bg-blue-50 text-(--brand) mb-1">
                <UIcon name="i-lucide-wrench" class="size-6" />
              </div>
              <h3 class="font-bold text-slate-900">Specialty</h3>
              <p class="text-sm text-slate-600">Repair Services & Maintenance</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                About Our Business
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Dedicated Plumbing Professionals You Can Trust in {{ businessCity }}
              </h2>
              <p class="text-slate-600 leading-relaxed">
                {{ businessTitle }} provides dependable plumbing services throughout {{ businessCity }}, {{ businessState }} and surrounding areas. Whether you are dealing with urgent repairs, routine maintenance, or fixture replacements, our team is committed to delivering professional workmanship and dependable customer service.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="mt-1 flex-shrink-0 w-5 h-5 rounded-full bg-blue-100 text-(--brand) flex items-center justify-center font-bold text-xs">✓</div>
                  <p class="text-slate-700 text-sm">Responsive scheduling and transparent communication for every project.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 flex-shrink-0 w-5 h-5 rounded-full bg-blue-100 text-(--brand) flex items-center justify-center font-bold text-xs">✓</div>
                  <p class="text-slate-700 text-sm">Specialized expertise in repair services, drain maintenance, and home plumbing upkeep.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 flex-shrink-0 w-5 h-5 rounded-full bg-blue-100 text-(--brand) flex items-center justify-center font-bold text-xs">✓</div>
                  <p class="text-slate-700 text-sm">Convenient payment options including major credit cards.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-4/3 bg-slate-200">
                    <img
                      :src="galleryImages[1] || galleryImages[0] || 'https://images.unsplash.com/photo-1542013936693-893e3d6e5306?auto=format&fit=crop&w=600&q=80'"
                      alt="Plumbing work in progress"
                      class="w-full h-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                  </div>
                  <div class="p-6 rounded-2xl bg-white border border-slate-200 shadow-xs space-y-2">
                    <div class="text-3xl font-extrabold text-(--brand)">4.0</div>
                    <div class="text-sm font-semibold text-slate-800">Overall Customer Rating</div>
                    <p class="text-xs text-slate-500">Based on verified local client feedback and reviews.</p>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="p-6 rounded-2xl bg-(--brand) text-white shadow-md space-y-3">
                    <UIcon name="i-lucide-clock" class="size-8 text-blue-200" />
                    <h3 class="font-bold text-lg">Prompt Scheduling</h3>
                    <p class="text-xs text-blue-100 leading-relaxed">Reach out today for dependable plumbing repairs and maintenance services.</p>
                  </div>
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-4/3 bg-slate-200">
                    <img
                      :src="galleryImages[2] || galleryImages[0] || 'https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&w=600&q=80'"
                      alt="Professional plumbing tools"
                      class="w-full h-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Our Professional Services & Offerings
            </h2>
            <p class="text-slate-600 text-lg">
              Dependable plumbing solutions tailored to residential properties in {{ businessCity }}.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 hover:border-blue-300 transition space-y-4 group">
              <div class="w-12 h-12 rounded-xl bg-blue-100 text-(--brand) flex items-center justify-center font-bold text-xl group-hover:bg-(--brand) group-hover:text-white transition">
                <UIcon name="i-lucide-wrench" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Repair Services</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Expert diagnosis and repair for leaking pipes, blocked lines, faucet issues, water heaters, and general residential plumbing problems.
              </p>
              <ul class="space-y-2 text-sm text-slate-700 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>Leak detection & pipe repair</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>Drain clearing & maintenance</span>
                </li>
              </ul>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 hover:border-blue-300 transition space-y-4 group">
              <div class="w-12 h-12 rounded-xl bg-blue-100 text-(--brand) flex items-center justify-center font-bold text-xl group-hover:bg-(--brand) group-hover:text-white transition">
                <UIcon name="i-lucide-home" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Residential Plumbing</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Comprehensive plumbing support for homeowners and rental properties. Prompt scheduling and clear estimates before work begins.
              </p>
              <ul class="space-y-2 text-sm text-slate-700 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>Rental property maintenance</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>Water heater replacements</span>
                </li>
              </ul>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200 hover:border-blue-300 transition space-y-4 group">
              <div class="w-12 h-12 rounded-xl bg-blue-100 text-(--brand) flex items-center justify-center font-bold text-xl group-hover:bg-(--brand) group-hover:text-white transition">
                <UIcon name="i-lucide-credit-card" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Convenient Payments</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                We make transactions straightforward and stress-free by accepting major credit cards, including MasterCard.
              </p>
              <ul class="space-y-2 text-sm text-slate-700 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>Credit cards accepted</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>Clear billing practices</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section id="why-us" class="py-20 lg:py-28 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-950 text-blue-300 text-xs font-bold uppercase tracking-wider">
                Why Choose Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
                Committed to Quality, Reliability, and Professionalism
              </h2>
              <p class="text-slate-300 leading-relaxed">
                Homeowners across {{ businessCity }} rely on {{ businessTitle }} for transparent communication, prompt scheduling, and effective plumbing solutions.
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 pt-4">
                <div class="space-y-2">
                  <div class="text-(--brand) font-bold text-xl flex items-center gap-2">
                    <UIcon name="i-lucide-phone-call" class="size-5" />
                    <span>Responsive Office</span>
                  </div>
                  <p class="text-sm text-slate-400">Pleasant office staff ready to answer your calls and coordinate scheduling promptly.</p>
                </div>
                <div class="space-y-2">
                  <div class="text-(--brand) font-bold text-xl flex items-center gap-2">
                    <UIcon name="i-lucide-home" class="size-5" />
                    <span>Multi-Home Care</span>
                  </div>
                  <p class="text-sm text-slate-400">Extensive experience maintaining residential properties and rental homes.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 bg-slate-800 p-8 sm:p-10 rounded-3xl border border-slate-700 space-y-6">
              <h3 class="text-2xl font-bold text-white">Need Plumbing Assistance?</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Contact our team today to discuss your plumbing requirements or schedule an appointment.
              </p>
              <div class="space-y-4 pt-2">
                <a
                  v-if="b?.phone"
                  :href="`tel:${b.phone}`"
                  class="flex items-center gap-4 p-4 rounded-2xl bg-slate-900 border border-slate-700 hover:border-blue-500 transition group"
                >
                  <div class="w-12 h-12 rounded-xl bg-blue-900/50 text-blue-400 flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-400 block font-medium">Call Us Directly</span>
                    <span class="text-lg font-bold text-white group-hover:text-blue-400 transition">{{ b.phone }}</span>
                  </div>
                </a>
                <div class="flex items-center gap-4 p-4 rounded-2xl bg-slate-900 border border-slate-700">
                  <div class="w-12 h-12 rounded-xl bg-blue-900/50 text-blue-400 flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-400 block font-medium">Office Location</span>
                    <span class="text-base font-bold text-white">{{ b.address || '1219 Oxley St, Kenner, LA 70062' }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Business & Work Gallery
            </h2>
            <p class="text-slate-600 text-lg">
              Visual overview of our location and operations in {{ businessCity }}.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages.slice(0, 6)"
              :key="idx"
              class="rounded-2xl overflow-hidden shadow-md aspect-4/3 bg-slate-100 border border-slate-200 group"
            >
              <img
                :src="img"
                :alt="`${businessTitle} gallery image ${idx + 1}`"
                class="w-full h-full object-cover transition duration-300 group-hover:scale-105"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Selected Reviews
              </h2>
              <p class="text-slate-600 text-lg">
                See what clients in {{ businessCity }} have to say about our plumbing services.
              </p>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-4 bg-white p-4 rounded-2xl border border-slate-200 shadow-xs">
              <div class="text-3xl font-extrabold text-slate-900">{{ b.review_rating }}.0</div>
              <div>
                <div class="flex items-center text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-500" />
                  </template>
                </div>
                <p class="text-xs text-slate-500 mt-0.5">Based on {{ b.review_count || 24 }} Google reviews</p>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div v-if="validReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(rev, idx) in validReviews"
              :key="rev?.review_id || idx"
              class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-blue-100 text-(--brand) font-bold flex items-center justify-center overflow-hidden">
                      <img
                        v-if="rev?.ProfilePicture"
                        :src="rev.ProfilePicture"
                        :alt="rev?.Name || 'Reviewer'"
                        class="w-full h-full object-cover"
                        referrerpolicy="no-referrer"
                        @error="($event.target as HTMLElement).style.display = 'none'"
                      />
                      <span v-else>{{ (rev?.Name || 'C').charAt(0) }}</span>
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-sm">{{ rev?.Name || 'Client' }}</h4>
                      <p class="text-xs text-slate-500">{{ rev?.When || 'Verified review' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <template v-for="i in Number(rev?.Rating || 5)" :key="i">
                      <UIcon name="i-lucide-star" class="size-3.5 fill-amber-500" />
                    </template>
                  </div>
                </div>
                <p class="text-slate-600 text-sm leading-relaxed line-clamp-6">
                  "{{ cleanString(rev?.text_original || rev?.Description) }}"
                </p>
              </div>
              <div v-if="rev?.author_url" class="pt-4 border-t border-slate-100 flex justify-end">
                <a
                  :href="rev.author_url"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-xs font-semibold text-(--brand) hover:underline inline-flex items-center gap-1"
                >
                  <span>View original review</span>
                  <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-slate-500">
            <p>No reviews currently available to display.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-lg">
              Visit our office or contact us during our standard operating hours.
            </p>
          </div>

          <div class="bg-slate-50 rounded-3xl border border-slate-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-slate-200">
              <div
                v-for="(hoursList, dayName) in (b?.open_hours || {
                  Monday: ['8:30 AM–5 PM'],
                  Tuesday: ['8:30 AM–5 PM'],
                  Wednesday: ['8:30 AM–5 PM'],
                  Thursday: ['8:30 AM–5 PM'],
                  Friday: ['8:30 AM–5 PM'],
                  Saturday: ['Closed'],
                  Sunday: ['Closed']
                })"
                :key="dayName"
                class="px-6 py-4 flex items-center justify-between transition"
                :class="{'bg-blue-50/60 font-semibold text-(--brand-ink)': dayName === currentDayName}"
              >
                <div class="flex items-center gap-3">
                  <span class="text-slate-900 font-medium">{{ dayName }}</span>
                  <span
                    v-if="dayName === currentDayName"
                    class="text-xs px-2 py-0.5 rounded-full bg-blue-100 text-(--brand) font-semibold"
                  >
                    Today
                  </span>
                </div>
                <span class="text-slate-600 text-sm">
                  {{ Array.isArray(hoursList) ? hoursList.join(', ') : hoursList }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                Our Location
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Visit or Contact Us in {{ businessCity }}
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Conveniently located to serve {{ businessCity }} and the surrounding Louisiana communities.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-white shadow-xs text-(--brand) border border-slate-200 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Address</h4>
                    <p class="text-slate-600 text-sm">{{ b?.address || '1219 Oxley St, Kenner, LA 70062' }}</p>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-white shadow-xs text-(--brand) border border-slate-200 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Phone</h4>
                    <a :href="`tel:${b.phone}`" class="text-(--brand) hover:underline text-sm font-medium">{{ b.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  v-if="b?.link"
                  :href="b.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-white border border-slate-200 text-slate-800 font-semibold text-sm hover:bg-slate-50 transition shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 text-(--brand)" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Embed -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-lg border border-slate-200 bg-white aspect-16/9 relative">
                <iframe
                  title="Google Maps Location"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${encodeURIComponent(b?.address || '1219 Oxley St, Kenner, LA 70062')}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-lg">
              Find answers to common questions about our services, hours, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group p-6 rounded-2xl bg-slate-50 border border-slate-200 transition open:bg-blue-50/30 open:border-blue-200">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are open Monday through Friday from 8:30 AM to 5:00 PM. We are closed on Saturdays and Sundays.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-slate-50 border border-slate-200 transition open:bg-blue-50/30 open:border-blue-200">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>Where is your office located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                Our office is located at {{ b?.address || '1219 Oxley St, Kenner, LA 70062' }}. We serve {{ businessCity }} and surrounding areas.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-slate-50 border border-slate-200 transition open:bg-blue-50/30 open:border-blue-200">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>What payment methods do you accept?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We accept major credit cards including MasterCard for convenient and secure transactions.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-slate-50 border border-slate-200 transition open:bg-blue-50/30 open:border-blue-200">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>What plumbing services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We specialize in residential repair services, plumbing maintenance, leak diagnosis, fixture work, and reliable property upkeep.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Column: Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Contact {{ businessTitle }}
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Reach out to discuss your plumbing needs or schedule a service appointment with our professional team.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-slate-200 shadow-xs">
                  <div class="w-10 h-10 rounded-xl bg-blue-50 text-(--brand) flex items-center justify-center font-bold">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-500 block">Phone</span>
                    <a :href="`tel:${b.phone}`" class="text-slate-900 font-bold hover:text-(--brand) transition">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-slate-200 shadow-xs">
                  <div class="w-10 h-10 rounded-xl bg-blue-50 text-(--brand) flex items-center justify-center font-bold">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-500 block">Address</span>
                    <span class="text-slate-900 font-bold text-sm">{{ b?.address || '1219 Oxley St, Kenner, LA 70062' }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-slate-200 shadow-xs">
                  <div class="w-10 h-10 rounded-xl bg-blue-50 text-(--brand) flex items-center justify-center font-bold">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-500 block">Hours</span>
                    <span class="text-slate-900 font-bold text-sm">Mon-Fri: 8:30 AM - 5 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Column: Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-slate-200 shadow-lg space-y-6">
                <div>
                  <h3 class="text-xl font-bold text-slate-900">Send Us a Message</h3>
                  <p class="text-slate-600 text-sm mt-1">Fill out the form below to prepare your enquiry.</p>
                </div>

                <form @submit.prevent="handleContactSubmit" class="space-y-4">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-1.5">
                      <label for="name" class="block text-sm font-semibold text-slate-700">Full Name <span class="text-red-500">*</span></label>
                      <input
                        type="text"
                        id="name"
                        v-model="form.name"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-blue-600 text-slate-900 text-sm bg-white"
                      />
                    </div>
                    <div class="space-y-1.5">
                      <label for="email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-red-500">*</span></label>
                      <input
                        type="email"
                        id="email"
                        v-model="form.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-blue-600 text-slate-900 text-sm bg-white"
                      />
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                    <input
                      type="tel"
                      id="phone"
                      v-model="form.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="(504) 000-0000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-blue-600 text-slate-900 text-sm bg-white"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="message" class="block text-sm font-semibold text-slate-700">Message <span class="text-red-500">*</span></label>
                    <textarea
                      id="message"
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Describe your plumbing repair needs..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-blue-600 text-slate-900 text-sm bg-white resize-y"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-3 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-green-50 text-green-800 text-sm font-medium space-y-1" aria-live="polite">
                    <p class="font-bold">Email client prepared successfully!</p>
                    <p class="text-xs">Your email app should have opened with your message. If it did not, please call us directly at <strong>{{ b?.phone || '(504) 738-3587' }}</strong>.</p>
                  </div>

                  <div class="pt-2">
                    <UButton
                      type="submit"
                      size="lg"
                      class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-4 rounded-xl shadow-md transition h-12"
                      :disabled="formStatus === 'sending'"
                    >
                      {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry' }}
                    </UButton>
                    <p class="text-xs text-slate-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-lg bg-blue-900 text-blue-300 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-wrench" class="size-4" />
              </div>
              <span class="font-bold text-white text-lg tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed">
              Reliable plumbing repair services and professional residential maintenance in {{ businessCity }}, {{ businessState }}.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="font-bold text-white text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition">Services</a></li>
              <li><a href="#why-us" class="hover:text-white transition">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition">Customer Reviews</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="font-bold text-white text-sm">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white transition">{{ b.phone }}</a></li>
              <li><span>{{ b?.address || '1219 Oxley St, Kenner, LA 70062' }}</span></li>
              <li><span>Mon - Fri: 8:30 AM - 5 PM</span></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="font-bold text-white text-sm">Services & Payments</h4>
            <p class="text-sm text-slate-400 leading-relaxed">
              Repair services, drain maintenance, and credit cards accepted (MasterCard).
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 text-center text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 flex items-center gap-3 pb-[env(safe-area-inset-bottom)] shadow-xl">
      <a
        v-if="b?.phone"
        :href="`tel:${b.phone}`"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs hover:bg-(--brand-dark) transition"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <UButton
        to="#contact"
        class="flex-1 justify-center py-3 px-4 rounded-xl border border-slate-300 font-semibold text-slate-800 bg-white hover:bg-slate-50 text-sm"
      >
        Enquire
      </UButton>
    </div>
  </div>
</template>
