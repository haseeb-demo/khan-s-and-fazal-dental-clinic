<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: "Khan's and Fazal Dental Clinic",
  category: "Dental clinic",
  categories: ["Dental clinic", "Dentist"],
  address: "3rd Floor, Khan's and Fazal Dental Clinic, 18-A Gizri Blvd Rd, D.H.A. Phase 4 Phase 4 Defence Housing Authority, Karachi, 75500, Pakistan",
  complete_address: {
    borough: "D.H.A. Phase 4 Defence Housing Authority",
    street: "3rd Floor, 18-A Gizri Blvd Rd",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  latitude: 24.8286914,
  longitude: 67.0505599,
  phone: "+92 21 35822449",
  review_count: 41,
  review_rating: 4.4,
  reviews_per_rating: { "1": 5, "2": 0, "3": 1, "4": 3, "5": 32 },
  open_hours: {
    Friday: ["9:30 AM–7:30 PM"],
    Monday: ["9:30 AM–7:30 PM"],
    Saturday: ["9:30 AM–7:30 PM"],
    Sunday: ["Closed"],
    Thursday: ["9:30 AM–7:30 PM"],
    Tuesday: ["9:30 AM–7:30 PM"],
    Wednesday: ["9:30 AM–7:30 PM"]
  },
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLf_foUz24yRsQ-NOe4LZm1ITBBZdD0HUvj3AgHRgJVRuqlTH7vkuhTQ6av1DOd4o0n6SVsoRX3LfFRdwel5oBC8Fqo9tYbBWQ9dXxw6tteHj6RltQxkqDWaIhsFYYKOHxXvt3QFQg=w499-h240-k-no",
  user_reviews: []
})

const siteTitle = computed(() => b.value?.title || "Khan's and Fazal Dental Clinic")
const siteCategory = computed(() => b.value?.category || "Dental clinic")
const siteCity = computed(() => b.value?.complete_address?.city || "Karachi")

useSeoMeta({
  title: `${siteTitle.value} | ${siteCategory.value} in ${siteCity.value}`,
  description: `Professional dental care and compassionate treatment at ${siteTitle.value} in ${siteCity.value}. Rated ${b.value?.review_rating || 4.4} out of 5 stars based on ${b.value?.review_count || 41} reviews.`,
  ogTitle: `${siteTitle.value} | ${siteCategory.value}`,
  ogDescription: `Professional dental care and compassionate treatment in ${siteCity.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${siteTitle.value}`,
  twitterDescription: `Professional dental care and compassionate treatment in ${siteCity.value}.`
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
    name: siteTitle.value
  }),
  defineWebSite({
    name: siteTitle.value
  }),
  defineLocalBusiness({
    name: siteTitle.value,
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      streetAddress: b.value?.complete_address?.street || undefined,
      addressLocality: b.value?.complete_address?.city || undefined,
      postalCode: b.value?.complete_address?.postal_code || undefined,
      addressCountry: b.value?.complete_address?.country || undefined
    },
    geo: {
      latitude: b.value?.latitude || undefined,
      longitude: b.value?.longitude || b.value?.longtitude || undefined
    },
    aggregateRating: {
      ratingValue: b.value?.review_rating || undefined,
      reviewCount: b.value?.review_count || undefined
    }
  })
])

const mobileMenuOpen = ref(false)
const activeDay = ref('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'UTC'
    const todayStr = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    }).format(new Date())
    activeDay.value = todayStr
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    activeDay.value = days[new Date().getDay()]
  }
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

const cleanPhone = computed(() => cleanString(b.value?.phone))
const cleanAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return cleanString(b.value?.address)
  const parts = [
    addr.street,
    addr.borough,
    addr.city,
    addr.postal_code,
    addr.country
  ].filter(Boolean)
  return parts.join(', ')
})

const telLink = computed(() => {
  const p = cleanPhone.value
  if (!p) return ''
  return `tel:${p.replace(/[^\d+]/g, '')}`
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (typeof lat === 'number' && typeof lon === 'number' && Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = cleanAddress.value
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const mapDirectionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (typeof lat === 'number' && typeof lon === 'number' && Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  }
  const addr = cleanAddress.value
  if (addr) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
  }
  return ''
})

const reviewsList = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => {
    const text = cleanString(r?.text_original || r?.Description || r?.text_translated)
    return text.length > 0
  }).slice(0, 6)
})

const faqList = [
  {
    q: 'What are your operating hours?',
    a: 'We are open Monday through Saturday from 9:30 AM to 7:30 PM. We are closed on Sundays.'
  },
  {
    q: 'How can I schedule an appointment?',
    a: 'You can easily book an appointment by calling us directly at ' + (cleanPhone.value || 'our clinic phone number') + ' or by using our online contact form to send an enquiry.'
  },
  {
    q: 'Where is the clinic located?',
    a: 'Our clinic is conveniently located at ' + (cleanAddress.value || 'Karachi, Pakistan') + '.'
  },
  {
    q: 'Do you treat patients of all ages, including children?',
    a: 'Yes, our experienced clinical team provides patient, compassionate dental care for patients of all ages, creating a comfortable and reassuring environment for young children.'
  }
]

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  formErrorMsg.value = ''
  
  if (formWebsite.value) {
    // Honeypot triggered, simulate silent success
    formStatus.value = 'success'
    return
  }

  const name = cleanString(formName.value)
  const email = cleanString(formEmail.value)
  const message = cleanString(formMessage.value)

  if (!name || name.length > 100) {
    formErrorMsg.value = 'Please provide a valid name (under 100 characters).'
    formStatus.value = 'error'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formErrorMsg.value = 'Please provide a valid email address.'
    formStatus.value = 'error'
    return
  }

  if (!message || message.length > 2000) {
    formErrorMsg.value = 'Please provide a message (under 2000 characters).'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = (Array.isArray(b.value?.emails) && b.value.emails[0]) ? b.value.emails[0] : 'contact@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formErrorMsg.value = 'Unable to open email client automatically. Please contact us directly.'
    formStatus.value = 'error'
  }
}
</script>

<template>
  <div class="min-h-dvh flex flex-col bg-white text-gray-900 font-sans selection:bg-teal-100 selection:text-teal-900 [--brand:#0d9488] [--brand-dark:#0f766e] [--brand-soft:#f0fdfa] [--brand-ink:#115e59]">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 shadow-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand) font-bold text-lg shadow-xs group-hover:bg-(--brand) group-hover:text-white transition-colors">
            {{ siteTitle.charAt(0) }}
          </div>
          <div class="flex flex-col">
            <span class="font-semibold text-gray-900 tracking-tight text-base sm:text-lg line-clamp-1">{{ siteTitle }}</span>
            <span class="text-xs text-gray-500 font-medium">{{ siteCategory }}</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-gray-600 hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden sm:flex items-center gap-3">
          <a v-if="cleanPhone" :href="telLink" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-medium bg-(--brand-soft) text-(--brand-ink) hover:bg-teal-100 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            <span>{{ cleanPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-medium bg-(--brand) text-white hover:bg-(--brand-dark) shadow-xs transition-colors">
            Book Appointment
          </a>
        </div>

        <button 
          class="md:hidden p-2 rounded-xl text-gray-700 hover:bg-gray-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-label="Toggle mobile menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a 
          href="#services" 
          class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a 
          href="#hours" 
          class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a 
          href="#contact" 
          class="block px-3 py-2 rounded-lg text-base font-medium text-gray-700 hover:bg-gray-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="cleanPhone" :href="telLink" class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium bg-(--brand-soft) text-(--brand-ink)">
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            <span>{{ cleanPhone }}</span>
          </a>
          <a href="#contact" class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium bg-(--brand) text-white shadow-xs" @click="mobileMenuOpen = false">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content" class="flex-grow">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-16 sm:py-24 lg:py-32 bg-linear-to-b from-(--brand-soft) to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-white text-(--brand-ink) border border-teal-100 shadow-xs text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4 text-(--brand)" />
                <span>{{ siteCategory }} in {{ siteCity }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-gray-900 text-balance">
                {{ siteTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-gray-600 max-w-2xl mx-auto lg:mx-0 text-pretty font-normal">
                Committed to delivering professional, patient-focused dental care with modern facilities, warm hospitality, and relieving clinical expertise in {{ siteCity }}.
              </p>

              <div v-if="b?.review_rating && b?.review_count" class="flex flex-wrap items-center justify-center lg:justify-start gap-3 pt-1">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <span class="font-semibold text-gray-900">{{ b.review_rating }} / 5.0</span>
                <span class="text-gray-400">•</span>
                <span class="text-gray-600 font-medium">{{ b.review_count }} verified patient reviews</span>
              </div>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium bg-(--brand) text-white hover:bg-(--brand-dark) shadow-md transition-all hover:shadow-lg"
                >
                  Book Your Visit
                  <UIcon name="i-lucide-arrow-right" class="size-4 ml-2" />
                </a>
                <a 
                  v-if="cleanPhone"
                  :href="telLink"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium bg-white text-gray-700 hover:bg-gray-50 border border-gray-200 shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
                  Call Clinic Now
                </a>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-gray-100">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    :alt="siteTitle"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-heart-pulse" class="size-16 mb-4" />
                    <span class="text-lg font-semibold text-center">{{ siteTitle }}</span>
                  </div>
                </div>

                <!-- Floating reassurance card -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-gray-100 hidden sm:flex items-center gap-3">
                  <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-users" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-gray-500 font-medium">Patient Care</p>
                    <p class="text-sm font-bold text-gray-900">Anxiety-Free Approach</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-gray-100 bg-gray-50/50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 bg-white rounded-2xl shadow-xs border border-gray-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-2">
                <UIcon name="i-lucide-star" class="size-5 fill-(--brand)" />
              </div>
              <span class="text-2xl font-bold text-gray-900">{{ b?.review_rating || '4.4' }}</span>
              <span class="text-xs text-gray-500 font-medium mt-0.5">Overall Rating</span>
            </div>

            <div class="p-4 bg-white rounded-2xl shadow-xs border border-gray-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-2">
                <UIcon name="i-lucide-message-square" class="size-5" />
              </div>
              <span class="text-2xl font-bold text-gray-900">{{ b?.review_count || '41' }}+</span>
              <span class="text-xs text-gray-500 font-medium mt-0.5">Verified Reviews</span>
            </div>

            <div class="p-4 bg-white rounded-2xl shadow-xs border border-gray-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-2">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <span class="text-sm font-bold text-gray-900 line-clamp-1">{{ b?.complete_address?.borough || siteCity }}</span>
              <span class="text-xs text-gray-500 font-medium mt-0.5">Prime Location</span>
            </div>

            <div class="p-4 bg-white rounded-2xl shadow-xs border border-gray-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-2">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <span class="text-sm font-bold text-gray-900">Mon - Sat</span>
              <span class="text-xs text-gray-500 font-medium mt-0.5">9:30 AM – 7:30 PM</span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                About Our Practice
              </div>

              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
                Decades of Trusted Dental Excellence in {{ siteCity }}
              </h2>

              <p class="text-base sm:text-lg text-gray-600 leading-relaxed font-normal">
                Patients consistently highlight our compassionate approach, professional expertise, and calming environment. Whether you require routine preventive care, restorative procedures, or specialized treatments, our experienced team ensures your comfort every step of the way.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Anxiety-Free Dentistry</h3>
                    <p class="text-sm text-gray-600">Special attention to patients with dental anxiety through reassuring, compassionate, and non-judgmental care.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Experienced Clinical Team</h3>
                    <p class="text-sm text-gray-600">Skilled practitioners dedicated to thorough explanations, transparent treatment planning, and top-tier clinical outcomes.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Family & Child Friendly</h3>
                    <p class="text-sm text-gray-600">Gentle pediatric dental care tailored to ensure young children feel completely safe and secure during their visits.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-gray-50 p-8 sm:p-10 rounded-3xl border border-gray-100 shadow-sm relative space-y-6">
                <h3 class="text-xl font-bold text-gray-900">Practice Overview</h3>
                
                <div class="space-y-4 divide-y divide-gray-200">
                  <div class="flex justify-between py-3">
                    <span class="text-sm font-medium text-gray-500">Primary Specialization</span>
                    <span class="text-sm font-semibold text-gray-900">Dental Clinic & Dentistry</span>
                  </div>
                  <div class="flex justify-between py-3">
                    <span class="text-sm font-medium text-gray-500">Location Area</span>
                    <span class="text-sm font-semibold text-gray-900">{{ b?.complete_address?.borough || siteCity }}</span>
                  </div>
                  <div class="flex justify-between py-3">
                    <span class="text-sm font-medium text-gray-500">Patient Satisfaction</span>
                    <span class="text-sm font-semibold text-gray-900">4.4 / 5.0 (41+ reviews)</span>
                  </div>
                  <div class="flex justify-between py-3">
                    <span class="text-sm font-medium text-gray-500">Operating Days</span>
                    <span class="text-sm font-semibold text-gray-900">Monday – Saturday</span>
                  </div>
                </div>

                <div class="pt-2">
                  <a href="#contact" class="w-full inline-flex items-center justify-center px-6 py-3 rounded-xl text-sm font-medium bg-gray-900 text-white hover:bg-gray-800 transition-colors">
                    Schedule Your Consultation
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 sm:py-28 bg-gray-50/50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Our Professional Care
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Comprehensive Dental Services
            </h2>
            <p class="text-base sm:text-lg text-gray-600 font-normal">
              We offer a full spectrum of dental treatments tailored to maintain your oral health, restore your smile, and ensure complete peace of mind.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-3xl border border-gray-100 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-stethoscope" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-gray-900">Preventive & Check-ups</h3>
                <p class="text-sm text-gray-600 leading-relaxed font-normal">
                  Regular examinations, professional cleaning, and diagnostic care designed to prevent dental issues before they start and keep your smile healthy.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-gray-100">
                <span class="text-xs font-semibold text-(--brand) uppercase tracking-wider">Routine Care</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-gray-100 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-gray-900">Restorative & Surgery</h3>
                <p class="text-sm text-gray-600 leading-relaxed font-normal">
                  Expert treatments including fillings, extractions (such as wisdom teeth), and complex restorative procedures performed with precision and care.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-gray-100">
                <span class="text-xs font-semibold text-(--brand) uppercase tracking-wider">Advanced Treatment</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-gray-100 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-gray-900">Pediatric Dentistry</h3>
                <p class="text-sm text-gray-600 leading-relaxed font-normal">
                  Patient and friendly dental care specifically adapted for young children, ensuring positive early experiences and lifelong healthy habits.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-gray-100">
                <span class="text-xs font-semibold text-(--brand) uppercase tracking-wider">Family Care</span>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready to Experience Gentle, Professional Dental Care?
          </h2>
          <p class="text-lg text-teal-100 max-w-2xl mx-auto font-normal text-pretty">
            Join our many satisfied patients in {{ siteCity }}. Schedule your appointment today and let our experienced team take care of your smile.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium bg-white text-(--brand-ink) hover:bg-teal-50 shadow-md transition-colors">
              Book Your Appointment
            </a>
            <a v-if="cleanPhone" :href="telLink" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium bg-teal-800 text-white hover:bg-teal-900 transition-colors">
              <UIcon name="i-lucide-phone" class="size-4 mr-2" />
              Call {{ cleanPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Selected Patient Reviews
            </h2>
            <p class="text-base sm:text-lg text-gray-600 font-normal">
              Read authentic experiences shared by patients who trust us with their dental health.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(review, index) in reviewsList" 
              :key="review.review_id || index"
              class="bg-gray-50/70 p-8 rounded-3xl border border-gray-100 flex flex-col justify-between shadow-xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-xs text-gray-400 font-medium">{{ review.When || 'Verified patient' }}</span>
                </div>

                <p class="text-sm text-gray-700 leading-relaxed italic font-normal line-clamp-6">
                  "{{ review.text_original || review.Description || review.text_translated }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-6 mt-6 border-t border-gray-200/60">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-semibold flex items-center justify-center text-sm shrink-0">
                  {{ (review.Name || 'P').charAt(0).toUpperCase() }}
                </div>
                <div class="flex flex-col min-w-0">
                  <span class="text-sm font-semibold text-gray-900 truncate">{{ review.Name || 'Verified Patient' }}</span>
                  <span class="text-xs text-gray-500">Google Reviewer</span>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-gray-500">
            No reviews available at the moment.
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 sm:py-28 bg-gray-50/50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Working Hours
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              When We Are Open
            </h2>
            <p class="text-base text-gray-600 font-normal">
              Visit our clinic during our regular operating hours. Please call ahead to confirm availability.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-gray-100 shadow-sm overflow-hidden">
            <div class="divide-y divide-gray-100">
              <div 
                v-for="(hoursArray, day) in (b?.open_hours || {})" 
                :key="day"
                class="px-6 sm:px-8 py-4 flex items-center justify-between transition-colors"
                :class="{ 'bg-(--brand-soft)/60 font-semibold text-(--brand-ink)': day === activeDay }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-gray-900 font-medium">{{ day }}</span>
                  <span v-if="day === activeDay" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full font-normal">Today</span>
                </div>
                <span class="text-gray-600 font-medium text-sm sm:text-base">
                  {{ Array.isArray(hoursArray) ? hoursArray.join(', ') : hoursArray }}
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 sm:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                Find Us
              </div>

              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
                Clinic Location & Directions
              </h2>

              <p class="text-base text-gray-600 leading-relaxed font-normal">
                Conveniently situated in {{ siteCity }}, our clinic is easily accessible. Visit us or reach out via phone for precise navigation assistance.
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="cleanAddress" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Address</h3>
                    <p class="text-sm text-gray-600 mt-0.5">{{ cleanAddress }}</p>
                  </div>
                </div>

                <div v-if="cleanPhone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Phone</h3>
                    <p class="text-sm text-gray-600 mt-0.5">
                      <a :href="telLink" class="text-(--brand) hover:underline font-medium">{{ cleanPhone }}</a>
                    </p>
                  </div>
                </div>
              </div>

              <div v-if="mapDirectionsUrl" class="pt-4">
                <a 
                  :href="mapDirectionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-medium bg-gray-900 text-white hover:bg-gray-800 shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/10 rounded-3xl overflow-hidden shadow-lg border border-gray-200 bg-gray-100">
                <iframe 
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-gray-400">
                  Map location unavailable
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 sm:py-28 bg-gray-50/50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-gray-600 font-normal">
              Find quick answers to common questions about our clinic, appointments, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, index) in faqList" 
              :key="index"
              class="group bg-white rounded-2xl border border-gray-200/80 p-6 shadow-xs open:shadow-md transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-gray-900 text-lg select-none">
                <span>{{ faq.q }}</span>
                <span class="size-8 rounded-full bg-gray-50 flex items-center justify-center text-gray-500 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-gray-600 text-base leading-relaxed font-normal pt-2 border-t border-gray-100">
                {{ faq.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 sm:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                Get in Touch
              </div>

              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
                Contact Our Clinic
              </h2>

              <p class="text-base text-gray-600 leading-relaxed font-normal">
                Whether you need to book an appointment, ask a question about our services, or inquire about our opening hours, we are here to assist you.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="cleanPhone" class="flex items-center gap-4 p-4 rounded-2xl bg-gray-50 border border-gray-100">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-gray-500 font-medium block">Phone Enquiry</span>
                    <a :href="telLink" class="text-base font-bold text-gray-900 hover:text-(--brand)">{{ cleanPhone }}</a>
                  </div>
                </div>

                <div v-if="cleanAddress" class="flex items-center gap-4 p-4 rounded-2xl bg-gray-50 border border-gray-100">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-gray-500 font-medium block">Location</span>
                    <span class="text-sm font-semibold text-gray-900">{{ cleanAddress }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-gray-50 p-8 sm:p-10 rounded-3xl border border-gray-200/80 shadow-sm">
                
                <h3 class="text-xl font-bold text-gray-900 mb-2">Send Us a Message</h3>
                <p class="text-sm text-gray-600 mb-6">
                  Fill out the form below to prepare an email message directly to our clinic team.
                </p>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-5">
                    <div>
                      <label for="name" class="block text-sm font-medium text-gray-700 mb-1">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="formName" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-gray-300 bg-white text-gray-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-sm"
                      />
                    </div>

                    <div>
                      <label for="email" class="block text-sm font-medium text-gray-700 mb-1">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="formEmail" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-gray-300 bg-white text-gray-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-sm"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="phone" class="block text-sm font-medium text-gray-700 mb-1">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="formPhone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 ..."
                      class="w-full px-4 py-3 rounded-xl border border-gray-300 bg-white text-gray-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-sm"
                    />
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-medium text-gray-700 mb-1">Your Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="formMessage" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="Please let us know how we can help you..."
                      class="w-full px-4 py-3 rounded-xl border border-gray-300 bg-white text-gray-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-sm"
                    ></textarea>
                  </div>

                  <div v-if="formErrorMsg" class="p-3 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm" aria-live="polite">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-3 rounded-xl bg-teal-50 border border-teal-200 text-teal-800 text-sm" aria-live="polite">
                    Your email app should have opened. If it did not, contact us directly at <a v-if="b?.emails?.[0]" :href="`mailto:${b.emails[0]}`" class="underline font-semibold">{{ b.emails[0] }}</a> <span v-else>via phone.</span>
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      class="w-full py-3.5 px-6 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) shadow-sm transition-colors text-base"
                    >
                      Open Email App to Send Message
                    </button>
                    <p class="text-xs text-gray-500 text-center mt-3">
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
    <footer class="bg-gray-900 text-white pt-16 pb-24 sm:pb-16 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 pb-12 border-b border-gray-800">
          
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-xl bg-(--brand) flex items-center justify-center text-white font-bold text-base">
                {{ siteTitle.charAt(0) }}
              </div>
              <span class="font-bold text-lg tracking-tight text-white">{{ siteTitle }}</span>
            </div>
            <p class="text-sm text-gray-400 leading-relaxed font-normal">
              Professional, compassionate dental care and treatment in {{ siteCity }}. Dedicated to your oral health and comfort.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm text-gray-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider">Contact Info</h3>
            <ul class="space-y-2 text-sm text-gray-400">
              <li v-if="cleanPhone">
                <a :href="telLink" class="hover:text-white transition-colors">{{ cleanPhone }}</a>
              </li>
              <li v-if="cleanAddress" class="line-clamp-2">
                {{ cleanAddress }}
              </li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider">Hours</h3>
            <p class="text-sm text-gray-400">
              Monday – Saturday<br>
              9:30 AM – 7:30 PM<br>
              Sunday: Closed
            </p>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ siteTitle }}. All rights reserved.</p>
          <p>Professional {{ siteCategory.toLowerCase() }} services in {{ siteCity }}.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-gray-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a 
        v-if="cleanPhone" 
        :href="telLink"
        class="flex-1 inline-flex items-center justify-center py-3 px-4 rounded-xl text-sm font-medium bg-(--brand-soft) text-(--brand-ink) border border-teal-100"
      >
        <UIcon name="i-lucide-phone" class="size-4 mr-2" />
        Call Now
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center py-3 px-4 rounded-xl text-sm font-medium bg-(--brand) text-white shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4 mr-2" />
        Book Visit
      </a>
    </div>

  </div>
</template>
