<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'Dental BMP',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: '39c Lane 9, D.H.A Phase 6 Bukhari Commercial Area Phase 6 Defence Housing Authority, Karachi, 75500, Pakistan',
  phone: '+92 332 2404626',
  open_hours: {
    Monday: ['12–9 PM'],
    Tuesday: ['12–9 PM'],
    Wednesday: ['12–9 PM'],
    Thursday: ['12–9 PM'],
    Friday: ['12–9 PM'],
    Saturday: ['Closed'],
    Sunday: ['Closed']
  },
  complete_address: {
    street: '39c Lane 9',
    borough: 'D.H.A Phase 6 Bukhari Commercial Area Phase 6 Defence Housing Authority',
    city: 'Karachi',
    postal_code: '75500',
    country: 'PK'
  },
  latitude: 24.793542499999997,
  longitude: 67.0649502,
  timezone: 'Asia/Karachi',
  user_reviews: []
})

// SEO & Metadata
const seoTitle = computed(() => `${b.value?.title || 'Dental BMP'} | ${b.value?.category || 'Dental Clinic'} in Karachi`)
const seoDescription = computed(() => `Professional dental care at ${b.value?.title || 'Dental BMP'}, located at ${b.value?.address || 'Karachi'}. Contact us at ${b.value?.phone || ''}.`)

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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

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
  defineWebPage({
    name: seoTitle
  }),
  defineWebSite({
    name: computed(() => b.value?.title || 'Dental BMP')
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: computed(() => b.value?.title || 'Dental BMP'),
    telephone: computed(() => b.value?.phone || undefined),
    address: computed(() => {
      const addr = b.value?.complete_address
      return {
        '@type': 'PostalAddress',
        streetAddress: addr?.street || b.value?.address,
        addressLocality: addr?.city || 'Karachi',
        postalCode: addr?.postal_code || '75500',
        addressCountry: addr?.country || 'PK'
      }
    }),
    geo: computed(() => {
      const lat = b.value?.latitude
      const lon = b.value?.longitude || b.value?.longtitude
      if (lat && lon) {
        return {
          '@type': 'GeoCoordinates',
          latitude: lat,
          longitude: lon
        }
      }
      return undefined
    })
  })
])

// Helpers & State
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

const mobileMenuOpen = ref(false)
const currentDay = ref<string>('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: tz
    })
    currentDay.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDay.value = days[new Date().getDay()]
  }
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  
  if (form.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const message = cleanString(form.value.message)
  const phone = cleanString(form.value.phone)

  if (!name || name.length > 100) {
    formError.value = 'Please provide a valid name (up to 100 characters).'
    formStatus.value = 'error'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formError.value = 'Please provide a valid email address.'
    formStatus.value = 'error'
    return
  }

  if (!message || message.length > 2000) {
    formError.value = 'Please enter a message (up to 2000 characters).'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = 'info@dentalbmp.com' // Fallback or extracted
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formError.value = 'Could not open your email application automatically. Please contact us directly.'
  }
}

const images = computed(() => safeArray<string>(b.value?.images))
const thumbnail = computed(() => cleanString(b.value?.thumbnail))
const hasImages = computed(() => images.value.length > 0 || !!thumbnail.value)

const reviews = computed(() => {
  const base = safeArray<any>(b.value?.user_reviews)
  const ext = safeArray<any>(b.value?.user_reviews_extended)
  const combined = [...base, ...ext]
  const seen = new Set()
  return combined.filter(r => {
    const id = r?.review_id || r?.Name + r?.published_at
    if (!id || seen.has(id)) return false
    seen.add(id)
    const text = cleanString(r?.text_original || r?.text_translated || r?.Description)
    return text.length > 0
  })
})

const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return null
  return oh
})
</script>

<template>
  <div class="min-h-dvh flex flex-col bg-stone-50 text-stone-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 shadow-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 text-xl font-semibold tracking-tight text-stone-900">
          <span class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
            {{ (b?.title || 'D').charAt(0) }}
          </span>
          <span>{{ b?.title || 'Dental BMP' }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a v-if="hasImages" href="#gallery" class="hover:text-(--brand-ink) transition-colors">Gallery</a>
          <a v-if="reviews.length > 0" href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 hover:bg-stone-200 px-4 py-2.5 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-xl shadow-xs transition-colors">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)" @click="mobileMenuOpen = false">Services</a>
        <a v-if="hasImages" href="#gallery" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)" @click="mobileMenuOpen = false">Gallery</a>
        <a v-if="reviews.length > 0" href="#reviews" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)" @click="mobileMenuOpen = false">Hours</a>
        <a href="#contact" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand-ink)" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 w-full text-center font-semibold text-stone-900 bg-stone-100 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center w-full font-semibold text-white bg-(--brand) py-3 rounded-xl shadow-xs" @click="mobileMenuOpen = false">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content -->
    <main id="main-content" class="grow">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-white border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-plus" class="size-4" />
                <span>{{ b?.category || 'Professional Dental Care' }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ b?.title || 'Dental BMP' }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 font-normal leading-relaxed text-pretty">
                Dedicated professional dental care focused on your oral health, comfort, and a confident smile. Conveniently located in Karachi.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 rounded-xl shadow-sm transition-colors text-base">
                  Book an Appointment
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center gap-2 font-semibold text-stone-900 bg-stone-100 hover:bg-stone-200 px-8 py-4 rounded-xl transition-colors text-base">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>

              <!-- Quick Highlights Bar -->
              <div class="grid grid-cols-2 sm:grid-cols-3 gap-6 pt-6 border-t border-stone-100 text-sm text-stone-600">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-stone-100 flex items-center justify-center text-stone-900 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-semibold text-stone-900">Location</p>
                    <p class="text-xs text-stone-500 truncate max-w-[160px]">{{ b?.complete_address?.city || 'Karachi' }}</p>
                  </div>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-stone-100 flex items-center justify-center text-stone-900 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <p class="font-semibold text-stone-900">Hours</p>
                    <p class="text-xs text-stone-500">Mon - Fri: 12 PM - 9 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Hero Visual -->
            <div class="lg:col-span-5">
              <div class="relative rounded-3xl overflow-hidden bg-stone-100 border border-stone-200 shadow-xl aspect-4/3 flex items-center justify-center">
                <img 
                  v-if="thumbnail || images[0]" 
                  :src="thumbnail || images[0]" 
                  :alt="b?.title || 'Dental clinic'" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="flex flex-col items-center justify-center p-8 text-center text-stone-400">
                  <UIcon name="i-lucide-activity" class="size-16 text-(--brand) mb-3 opacity-80" />
                  <p class="font-medium text-stone-700 text-lg">{{ b?.title || 'Dental BMP' }}</p>
                  <p class="text-xs text-stone-500 mt-1">Professional Dental Care</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-bold tracking-wider uppercase text-(--brand-ink)">About Our Practice</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
              Committed to your dental health and comfortable experience
            </p>
            <p class="text-base sm:text-lg text-stone-600 leading-relaxed pt-2">
              {{ b?.description || 'Dental BMP provides expert dental treatments tailored to your unique needs. Located in the heart of Karachi, our clinic is equipped to handle comprehensive dental care with an emphasis on patient comfort, precision, and lasting oral hygiene.' }}
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mt-16">
            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-stone-900">Professional Care</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Focused clinical treatments and personalized advice to protect and enhance your smile.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-stone-900">Convenient Location</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Situated at {{ b?.complete_address?.street || '39c Lane 9' }}, easily accessible within Karachi.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-stone-900">Flexible Hours</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Open Monday through Friday from 12 PM to 9 PM to accommodate your schedule.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-white border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-bold tracking-wider uppercase text-(--brand-ink)">Our Offerings</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
              Specialized Dental Services
            </p>
            <p class="text-stone-600 text-base">
              Comprehensive dental clinic services delivered with professional expertise.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mt-16">
            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-white text-(--brand) shadow-xs flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-semibold text-stone-900">Preventive & General Care</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Routine check-ups, cleanings, and preventative treatments designed to maintain optimal oral health.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline">
                <span>Inquire about service</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-white text-(--brand) shadow-xs flex items-center justify-center">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-semibold text-stone-900">Restorative Treatments</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Restoring function and aesthetics to damaged or missing teeth with modern dental techniques.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline">
                <span>Inquire about service</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-white text-(--brand) shadow-xs flex items-center justify-center">
                  <UIcon name="i-lucide-shield-check" class="size-6" />
                </div>
                <h3 class="text-xl font-semibold text-stone-900">Consultation & Diagnosis</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Thorough examinations and professional diagnoses to determine the best course of action for your dental health.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline">
                <span>Inquire about service</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section (if images exist) -->
      <section v-if="hasImages" id="gallery" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold tracking-wider uppercase text-(--brand-ink)">Gallery</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Clinic & Environment</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in images.slice(0, 9)" 
              :key="idx"
              class="rounded-3xl overflow-hidden bg-stone-200 aspect-4/3 shadow-xs border border-stone-200"
            >
              <img 
                :src="img" 
                :alt="`${b?.title} photo ${idx + 1}`" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-y border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold tracking-wider uppercase text-(--brand-ink)">Schedule</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Opening Hours</p>
            <p class="text-stone-600 text-base">Plan your visit to our Karachi clinic.</p>
          </div>

          <div v-if="openHours" class="bg-stone-50 border border-stone-200 rounded-3xl p-6 sm:p-8 shadow-xs">
            <div class="divide-y divide-stone-200">
              <div 
                v-for="(times, day) in openHours" 
                :key="day"
                class="py-4 flex items-center justify-between first:pt-0 last:pb-0"
                :class="{ 'font-semibold text-(--brand-ink)': currentDay === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-stone-900">{{ day }}</span>
                  <UBadge v-if="currentDay === day" variant="subtle" color="primary" size="xs">Today</UBadge>
                </div>
                <div class="text-stone-600">
                  <span v-if="Array.isArray(times)">
                    <span v-for="(t, i) in times" :key="i">{{ t }}</span>
                  </span>
                  <span v-else>Closed</span>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-stone-500 py-8">
            Opening hours information is currently unavailable. Please contact us directly.
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="space-y-4">
                <h2 class="text-xs font-bold tracking-wider uppercase text-(--brand-ink)">Location</h2>
                <p class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Visit Our Clinic</p>
                <p class="text-stone-600 text-base leading-relaxed">
                  {{ b?.address || '39c Lane 9, D.H.A Phase 6 Bukhari Commercial Area Phase 6 Defence Housing Authority, Karachi, 75500, Pakistan' }}
                </p>
              </div>

              <div class="space-y-4 pt-2">
                <div v-if="b?.phone" class="flex items-center gap-3 text-stone-700">
                  <div class="size-10 rounded-xl bg-white shadow-xs border border-stone-200 flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-medium text-stone-500">Phone</p>
                    <a :href="`tel:${b.phone}`" class="font-semibold text-stone-900 hover:underline">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-stone-700">
                  <div class="size-10 rounded-xl bg-white shadow-xs border border-stone-200 flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-medium text-stone-500">Area</p>
                    <p class="font-semibold text-stone-900">{{ b?.complete_address?.borough || 'D.H.A Phase 6, Karachi' }}</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  v-if="b?.latitude && b?.longitude"
                  :href="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-6 py-3 rounded-xl shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden bg-stone-200 border border-stone-200 shadow-xl h-[400px]">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  title="Dental BMP Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-stone-500 bg-stone-100">
                  Map coordinates unavailable.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white border-y border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold tracking-wider uppercase text-(--brand-ink)">Support</h2>
            <p class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Frequently Asked Questions</p>
            <p class="text-stone-600 text-base">Clear answers regarding appointments, location, and services.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white transition-colors">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-base leading-relaxed">
                We are open Monday through Friday from 12 PM to 9 PM. We are closed on Saturdays and Sundays.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white transition-colors">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-base leading-relaxed">
                Our clinic is located at {{ b?.address || '39c Lane 9, D.H.A Phase 6 Bukhari Commercial Area Phase 6 Defence Housing Authority, Karachi, 75500, Pakistan' }}.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white transition-colors">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-base leading-relaxed">
                You can easily book an appointment by calling us directly at {{ b?.phone || '+92 332 2404626' }} or by filling out the contact form below.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-white transition-colors">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>What dental services do you provide?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-base leading-relaxed">
                We offer professional dental care including preventive check-ups, restorative treatments, and thorough diagnoses tailored to your oral health requirements.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <h2 class="text-xs font-bold tracking-wider uppercase text-(--brand-ink)">Get in Touch</h2>
                <p class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Contact Us</p>
                <p class="text-stone-600 text-base leading-relaxed">
                  Have questions or ready to book your visit? Reach out to us via phone or send an enquiry using the form.
                </p>
              </div>

              <div class="space-y-6">
                <div v-if="b?.phone" class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-white shadow-xs border border-stone-200 flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-medium text-stone-500">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-lg font-semibold text-stone-900 hover:underline">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-white shadow-xs border border-stone-200 flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-medium text-stone-500">Location</p>
                    <p class="text-base font-semibold text-stone-900">{{ b?.complete_address?.city || 'Karachi' }}</p>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-white shadow-xs border border-stone-200 flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-medium text-stone-500">Working Hours</p>
                    <p class="text-base font-semibold text-stone-900">Mon - Fri: 12 PM - 9 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-xl">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <div>
                    <h3 class="text-2xl font-bold text-stone-900 mb-2">Send an Enquiry</h3>
                    <p class="text-stone-600 text-sm">Fill out the form below to prepare your message.</p>
                  </div>

                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="space-y-4">
                    <div>
                      <label for="name" class="block text-sm font-medium text-stone-700 mb-1">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden text-stone-900 text-base bg-stone-50/50"
                        placeholder="John Doe"
                      />
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                      <div>
                        <label for="email" class="block text-sm font-medium text-stone-700 mb-1">Email Address <span class="text-red-500">*</span></label>
                        <input 
                          type="email" 
                          id="email" 
                          v-model="form.email" 
                          required 
                          maxlength="254"
                          autocomplete="email"
                          class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden text-stone-900 text-base bg-stone-50/50"
                          placeholder="john@example.com"
                        />
                      </div>

                      <div>
                        <label for="phone" class="block text-sm font-medium text-stone-700 mb-1">Phone Number (Optional)</label>
                        <input 
                          type="tel" 
                          id="phone" 
                          v-model="form.phone" 
                          maxlength="30"
                          autocomplete="tel"
                          class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden text-stone-900 text-base bg-stone-50/50"
                          placeholder="+92 ..."
                        />
                      </div>
                    </div>

                    <div>
                      <label for="message" class="block text-sm font-medium text-stone-700 mb-1">Your Message <span class="text-red-500">*</span></label>
                      <textarea 
                        id="message" 
                        v-model="form.message" 
                        required 
                        rows="4" 
                        maxlength="2000"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden text-stone-900 text-base bg-stone-50/50 resize-none"
                        placeholder="How can we help you with your dental care?"
                      ></textarea>
                    </div>
                  </div>

                  <div v-if="formError" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium space-y-1" aria-live="polite">
                    <p class="font-bold">Email application opened successfully.</p>
                    <p>Your email app should have opened with your message ready to send. If it did not, contact us directly at <span class="font-semibold">info@dentalbmp.com</span>.</p>
                  </div>

                  <div class="space-y-3">
                    <button 
                      type="submit" 
                      class="w-full py-4 px-6 rounded-xl text-white font-semibold bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors text-base flex items-center justify-center gap-2 cursor-pointer"
                    >
                      <UIcon name="i-lucide-send" class="size-5" />
                      <span>Send Enquiry</span>
                    </button>
                    <p class="text-xs text-stone-500 text-center">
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
    <footer class="bg-white border-t border-stone-200 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3 text-xl font-semibold text-stone-900">
              <span class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-sm">
                {{ (b?.title || 'D').charAt(0) }}
              </span>
              <span>{{ b?.title || 'Dental BMP' }}</span>
            </div>
            <p class="text-stone-600 text-sm max-w-sm leading-relaxed">
              Professional dental clinic in Karachi offering dedicated oral healthcare services and patient consultations.
            </p>
          </div>

          <div class="space-y-3">
            <p class="font-semibold text-stone-900 text-sm">Quick Links</p>
            <ul class="space-y-2 text-sm text-stone-600">
              <li><a href="#about" class="hover:text-(--brand-ink)">About</a></li>
              <li><a href="#services" class="hover:text-(--brand-ink)">Services</a></li>
              <li><a href="#hours" class="hover:text-(--brand-ink)">Hours</a></li>
              <li><a href="#location" class="hover:text-(--brand-ink)">Location</a></li>
              <li><a href="#contact" class="hover:text-(--brand-ink)">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <p class="font-semibold text-stone-900 text-sm">Contact Info</p>
            <ul class="space-y-2 text-sm text-stone-600">
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-(--brand-ink)">{{ b.phone }}</a></li>
              <li class="truncate">{{ b?.complete_address?.city || 'Karachi' }}</li>
              <li>Mon - Fri: 12 PM - 9 PM</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-100 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental BMP' }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#about" class="hover:text-stone-900">Privacy</a>
            <a href="#about" class="hover:text-stone-900">Terms</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[max(1rem,env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 flex items-center justify-center gap-2 font-semibold text-stone-900 bg-stone-100 hover:bg-stone-200 py-3 px-4 rounded-xl text-sm"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 flex items-center justify-center gap-2 font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) py-3 px-4 rounded-xl text-sm shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>
