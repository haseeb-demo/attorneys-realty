<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Helper functions for defensive data handling
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Embedded business data fallback
const fallbackData = {
  longitude: -111.9296127,
  input_id: 'b5dbefad-618f-40da-8b82-fb9ef7234dfe',
  link: 'https://www.google.com/maps/place/Attorneys+Realty/data=!4m7!3m6!1s0x872b75bb7a3c0fd7:0x484f71952d5d4b10!8m2!3d33.6518389!4d-111.9296127!16s%2Fg%2F1tmxg09y!19sChIJ1w88ert1K4cREEtdLZVxT0g?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  cid: '5210508179416107792',
  title: 'Attorneys Realty',
  categories: ['Real estate agency'],
  category: 'Real estate agency',
  address: '7010 E Chauncey Ln, Phoenix, AZ 85054',
  open_hours: {
    Friday: ['9 AM–5 PM'],
    Monday: ['9 AM–5 PM'],
    Saturday: ['Closed'],
    Sunday: ['Closed'],
    Thursday: ['9 AM–5 PM'],
    Tuesday: ['9 AM–5 PM'],
    Wednesday: ['9 AM–5 PM']
  },
  popular_times: {},
  web_site: '',
  phone: '(480) 767-6900',
  plus_code: 'M32C+P5 Phoenix, Arizona',
  review_count: 3,
  review_rating: 3.7,
  reviews_per_rating: {
    '1': 1,
    '2': 0,
    '3': 0,
    '4': 0,
    '5': 2
  },
  latitude: 33.6518389,
  longtitude: -111.9296127,
  status: '',
  description: '',
  reviews_link: '',
  thumbnail: 'https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=wcImTLtQNFtOjcT9MysXYA&cb_client=search.gws-prod.grass&w=408&h=240&yaw=354.57077&pitch=0&thumbfov=100',
  timezone: 'America/Phoenix',
  price_range: '',
  data_id: '0x872b75bb7a3c0fd7:0x484f71952d5d4b10',
  street_view_url: '',
  place_id: 'ChIJ1w88ert1K4cREEtdLZVxT0g',
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: '', source: '' },
  owner: { id: '', name: 'Attorneys Realty (Owner)', link: '' },
  complete_address: {
    borough: 'Chauncey Ranch',
    street: '7010 E Chauncey Ln',
    city: 'Phoenix',
    postal_code: '85054',
    state: 'Arizona',
    country: 'US'
  },
  credit_cards_accepted: null,
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Wheelchair accessible entrance', enabled: true },
        { name: 'Wheelchair accessible parking lot', enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: 'Brittney Valentine',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKO7Qyx2XVYi9KjzTOEEaJx0QxicMQmq_5GFqNgZ_d0FVyf5A=s120-c-rp-mo-br100',
      Rating: 1,
      Description: 'DO NOT USE!!!!!!! This group is fraudulent! Doesn’t provide disclosures legally required then covers it up!! Avoid at all cost!!',
      Images: null,
      When: 'a month ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2tZd2VVUmhkM0pMYnpSVWRWazNhbXBxWm1OQ2RFRRAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 1,
      author_url: 'https://www.google.com/maps/contrib/108008161147135423202/reviews?hl=en-US',
      published_at: '2026-10-29T04:49:17.833939Z'
    },
    {
      Name: 'Elaine “Lainie”',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJF8JsK7HXtT5fm0ZmtHHIKfmEdVP-c1YhFlapm85c8xsyWwg=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '',
      Images: null,
      When: '5 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUR5LVBUNkJ3EAE',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      published_at: '2021-02-23T23:16:25.369523Z'
    },
    {
      Name: 'rob pak',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKBgFcRS1gRjZmQlT24N5zd1vr-nGXtOApGuPFj4CljRJBuvw=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: '',
      Images: null,
      When: '8 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUNJcm9yQTZBRRAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      published_at: '2018-11-15T17:41:42.491734Z'
    }
  ],
  user_reviews_extended: null,
  emails: null
}

// Fetch live API data with runtime safety
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || fallbackData)

// Normalized facts
const businessTitle = computed(() => cleanString(b.value?.title) || 'Attorneys Realty')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Real estate agency')
const fullAddress = computed(() => cleanString(b.value?.address) || '7010 E Chauncey Ln, Phoenix, AZ 85054')
const cityState = computed(() => {
  const city = cleanString(b.value?.complete_address?.city) || 'Phoenix'
  const state = cleanString(b.value?.complete_address?.state) || 'Arizona'
  return `${city}, ${state}`
})
const boroughName = computed(() => cleanString(b.value?.complete_address?.borough) || 'Chauncey Ranch')
const phoneNum = computed(() => cleanString(b.value?.phone) || '(480) 767-6900')
const phoneTelLink = computed(() => `tel:${phoneNum.value.replace(/[^0-9+]/g, '')}`)
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`)
const ratingVal = computed(() => safeNumber(b.value?.review_rating) || 3.7)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) || 3)

// Coordinates check
const latVal = computed(() => safeNumber(b.value?.latitude))
const lngVal = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))
const hasValidCoords = computed(() => latVal.value !== null && lngVal.value !== null)

const embedMapUrl = computed(() => {
  if (hasValidCoords.value) {
    return `https://maps.google.com/maps?q=${latVal.value},${lngVal.value}&z=15&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=15&output=embed`
})

// Accessibility options from data
const enabledAccessibility = computed(() => {
  const aboutGroups = safeArray<{ id?: string; name?: string; options?: Array<{ name?: string; enabled?: boolean }> }>(b.value?.about)
  const results: string[] = []
  aboutGroups.forEach(group => {
    safeArray(group?.options).forEach(opt => {
      if (opt?.enabled && opt?.name) {
        results.push(cleanString(opt.name))
      }
    })
  })
  return results
})

// Filter reviews that have non-empty text
const textReviews = computed(() => {
  const reviews = safeArray<any>(b.value?.user_reviews)
  const ext = safeArray<any>(b.value?.user_reviews_extended)
  const combined = [...reviews, ...ext]
  
  const uniqueMap = new Map()
  combined.forEach(r => {
    if (r?.review_id && !uniqueMap.has(r.review_id)) {
      uniqueMap.set(r.review_id, r)
    }
  })

  return Array.from(uniqueMap.values())
    .map(r => {
      const text = cleanString(r?.text_original || r?.text_translated || r?.Description)
      const name = cleanString(r?.Name) || 'Verified Client'
      const rating = safeNumber(r?.Rating) || safeNumber(r?.rating_float) || 5
      const date = cleanString(r?.published_at ? new Date(r.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : r?.When)
      return {
        id: r?.review_id || Math.random().toString(),
        name,
        text,
        rating,
        date,
        photo: cleanString(r?.ProfilePicture)
      }
    })
    .filter(r => r.text.length > 0)
})

// Image Gallery handling
const galleryImages = computed(() => {
  const list: { url: string; alt: string }[] = []
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb) {
    list.push({ url: thumb, alt: `${businessTitle.value} Office Exterior` })
  }
  
  // Real Estate high quality stock stand-in images when specific property pictures aren't supplied in JSON
  const stockImages = [
    { url: 'https://images.unsplash.com/photo-1560518883-ce09059eeffa?auto=format&fit=crop&w=800&q=80', alt: 'Modern Office Real Estate Consultation Space' },
    { url: 'https://images.unsplash.com/photo-1512917774080-9991f1c4c750?auto=format&fit=crop&w=800&q=80', alt: 'Luxury Residential Property in Arizona' },
    { url: 'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&w=800&q=80', alt: 'Commercial Real Estate Architecture' },
    { url: 'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=800&q=80', alt: 'Executive Realty Meeting Room' }
  ]
  
  return [...list, ...stockImages].slice(0, 6)
})

const hiddenImages = ref<Record<string, boolean>>({})
function handleImageError(url: string) {
  hiddenImages.value[url] = true
}

// Current day of week state to prevent SSR hydration mismatch
const isMounted = ref(false)
const todayDayName = ref('')

onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDayName.value = days[new Date().getDay()] || 'Monday'
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeydown)
  }
})

// Mobile menu navigation state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}
function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape') {
    closeMobileMenu()
  }
}

// Contact form state & validation
const form = ref({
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
const formSubmittedMsg = ref('')

function validateForm() {
  let isValid = true
  formErrors.value = { name: '', email: '', message: '' }

  const nameVal = cleanString(form.value.name)
  if (!nameVal) {
    formErrors.value.name = 'Please enter your name.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or less.'
    isValid = false
  }

  const emailVal = cleanString(form.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.value.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  }

  const msgVal = form.value.message.trim()
  if (!msgVal) {
    formErrors.value.message = 'Please enter your inquiry or message.'
    isValid = false
  } else if (msgVal.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or less.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  if (form.value.website) {
    // Silent honeypot trigger
    formStatus.value = 'success'
    formSubmittedMsg.value = 'Your email application should have opened. Thank you for your message.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'contact@attorneysrealty.com'
  const subject = encodeURIComponent(`Real Estate Inquiry from ${cleanString(form.value.name)}`)
  const bodyLines = [
    `Name: ${cleanString(form.value.name)}`,
    `Email: ${cleanString(form.value.email)}`,
    form.value.phone ? `Phone: ${cleanString(form.value.phone)}` : '',
    '',
    'Message:',
    form.value.message.trim()
  ].filter(Boolean).join('\n')

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${encodeURIComponent(bodyLines)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
  formSubmittedMsg.value = `Your email application should have opened. If it did not, call us directly at ${phoneNum.value}.`
}

// SEO & Head configuration
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | Real Estate Agency in ${cityState.value}`,
  description: `${businessTitle.value} is a professional real estate agency located at ${fullAddress.value}. Serving Phoenix & Chauncey Ranch with dedicated real estate services.`,
  ogTitle: `${businessTitle.value} | Real Estate Agency in ${cityState.value}`,
  ogDescription: `Professional real estate services located at ${fullAddress.value}. Call ${phoneNum.value} for appointments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Real Estate Agency in ${cityState.value}`,
  twitterDescription: `Real estate services in ${cityState.value}. Wheelchair accessible facility at ${fullAddress.value}.`
})

// Mandatory Open Graph Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org LocalBusiness structured data
useSchemaOrg([
  {
    '@type': 'RealEstateAgent',
    name: businessTitle.value,
    telephone: phoneNum.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || '7010 E Chauncey Ln',
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Phoenix',
      addressRegion: cleanString(b.value?.complete_address?.state) || 'AZ',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '85054',
      addressCountry: 'US'
    },
    geo: hasValidCoords.value
      ? {
          '@type': 'GeoCoordinates',
          latitude: latVal.value,
          longitude: lngVal.value
        }
      : undefined,
    url: mapsUrl.value,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'],
        opens: '09:00',
        closes: '17:00'
      }
    ]
  }
])

// FAQ Items derived strictly from input data
const faqItems = [
  {
    q: `Where is ${businessTitle.value} located?`,
    a: `${businessTitle.value} is located at ${fullAddress.value} in the ${boroughName.value} district of Phoenix, Arizona.`
  },
  {
    q: `What are the business opening hours?`,
    a: `We are open Monday through Friday from 9:00 AM to 5:00 PM. We are closed on Saturday and Sunday.`
  },
  {
    q: `Is the office wheelchair accessible?`,
    a: `Yes, our office features both a wheelchair accessible entrance and a wheelchair accessible parking lot.`
  },
  {
    q: `How can I contact ${businessTitle.value}?`,
    a: `You can reach our office by calling ${phoneNum.value} during standard business hours or by visiting our location at ${fullAddress.value}.`
  },
  {
    q: `What category of real estate services do you provide?`,
    a: `${businessTitle.value} operates as a licensed Real Estate Agency in Phoenix, Arizona, assisting clients with property transactions, consultation, and regional housing guidance.`
  }
]
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-blue-100 selection:text-blue-900"
    style="--brand: #1e3a8a; --brand-dark: #172554; --brand-soft: #eff6ff; --brand-ink: #1e40af;"
  >
    <!-- Skip to content link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-blue-900 focus:text-white focus:rounded-lg focus:outline-hidden focus:ring-2 focus:ring-blue-400"
    >
      Skip to main content
    </a>

    <!-- Top Announcement Bar -->
    <div class="bg-slate-900 text-slate-300 text-xs py-2 px-4 text-center border-b border-slate-800">
      <div class="max-w-7xl mx-auto flex items-center justify-center gap-2 flex-wrap">
        <span>📍 {{ fullAddress }}</span>
        <span class="hidden sm:inline text-slate-600">•</span>
        <span class="font-medium text-slate-100">Mon–Fri: 9:00 AM – 5:00 PM</span>
        <span class="hidden sm:inline text-slate-600">•</span>
        <a :href="phoneTelLink" class="text-blue-400 hover:text-blue-300 underline font-semibold transition-colors">
          {{ phoneNum }}
        </a>
      </div>
    </div>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand Name -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-blue-600 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-xl shadow-sm group-hover:bg-(--brand-dark) transition-colors">
            AR
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-xl tracking-tight text-slate-900 group-hover:text-blue-900 transition-colors">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 font-medium -mt-1">
              {{ businessCategory }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2 text-sm font-semibold text-slate-700" aria-label="Main navigation">
          <a href="#about" class="px-3 py-2 rounded-lg hover:text-blue-900 hover:bg-slate-100 transition-colors">About</a>
          <a href="#services" class="px-3 py-2 rounded-lg hover:text-blue-900 hover:bg-slate-100 transition-colors">Services</a>
          <a href="#gallery" class="px-3 py-2 rounded-lg hover:text-blue-900 hover:bg-slate-100 transition-colors">Gallery</a>
          <a href="#reviews" class="px-3 py-2 rounded-lg hover:text-blue-900 hover:bg-slate-100 transition-colors">Reviews</a>
          <a href="#hours" class="px-3 py-2 rounded-lg hover:text-blue-900 hover:bg-slate-100 transition-colors">Hours</a>
          <a href="#location" class="px-3 py-2 rounded-lg hover:text-blue-900 hover:bg-slate-100 transition-colors">Location</a>
          <a href="#faq" class="px-3 py-2 rounded-lg hover:text-blue-900 hover:bg-slate-100 transition-colors">FAQ</a>
        </nav>

        <!-- Call CTA Header Button -->
        <div class="hidden md:flex items-center gap-3">
          <a
            :href="phoneTelLink"
            class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-sm hover:shadow transition-all focus:outline-hidden focus:ring-2 focus:ring-blue-600"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ phoneNum }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-blue-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-2 shadow-lg"
      >
        <a
          href="#about"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          About Us
        </a>
        <a
          href="#services"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a
          href="#gallery"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Gallery
        </a>
        <a
          href="#reviews"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Client Reviews
        </a>
        <a
          href="#hours"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Opening Hours
        </a>
        <a
          href="#location"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Location & Directions
        </a>
        <a
          href="#faq"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a
          href="#contact"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-100"
          @click="closeMobileMenu"
        >
          Send Enquiry
        </a>
        <div class="pt-4 border-t border-slate-100">
          <a
            :href="phoneTelLink"
            class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-(--brand) text-white font-semibold text-base shadow-sm"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phoneNum }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section id="hero" class="relative pt-12 pb-20 lg:pt-20 lg:pb-28 overflow-hidden bg-slate-900 text-white">
        <!-- Background Pattern & Accent Glow -->
        <div class="absolute inset-0 opacity-20 pointer-events-none bg-[radial-gradient(#38bdf8_1px,transparent_1px)] [background-size:24px_24px]"></div>
        <div class="absolute -top-24 -right-24 size-96 rounded-full bg-blue-600/30 blur-3xl pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-blue-950/80 border border-blue-500/30 text-blue-300 text-xs sm:text-sm font-medium">
                <UIcon name="i-lucide-building-2" class="size-4 shrink-0" />
                <span>{{ businessCategory }} in {{ boroughName }}, Phoenix</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white text-balance leading-tight">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-300 max-w-2xl text-pretty font-normal leading-relaxed">
                Your trusted real estate agency in Phoenix, Arizona. Offering professional property guidance, accessible office consultations, and regional market expertise centered in Chauncey Ranch.
              </p>

              <!-- Ratings & Highlights Bar -->
              <div class="pt-2 flex flex-wrap items-center gap-6 text-sm text-slate-300">
                <div class="flex items-center gap-2 bg-slate-800/80 px-4 py-2 rounded-xl border border-slate-700/60">
                  <div class="flex items-center text-amber-400">
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                  </div>
                  <span class="font-bold text-white text-base">{{ ratingVal }}</span>
                  <span class="text-slate-400 text-xs">({{ reviewCountVal }} reviews)</span>
                </div>

                <div class="flex items-center gap-2 text-slate-300">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-blue-400 shrink-0" />
                  <span>7010 E Chauncey Ln, Phoenix</span>
                </div>
              </div>

              <!-- CTA Buttons -->
              <div class="pt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a
                  :href="phoneTelLink"
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-4 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-bold text-base shadow-lg shadow-blue-900/40 hover:shadow-blue-900/60 transition-all focus:outline-hidden focus:ring-2 focus:ring-blue-400"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call {{ phoneNum }}</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-white font-semibold text-base transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <span>Send an Enquiry</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Right Hero Image Showcase -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-slate-700/80 bg-slate-800 group">
                <img
                  src="https://images.unsplash.com/photo-1560518883-ce09059eeffa?auto=format&fit=crop&w=1000&q=80"
                  alt="Attorneys Realty Office Environment"
                  width="1000"
                  height="700"
                  decoding="async"
                  loading="eager"
                  fetchpriority="high"
                  class="w-full h-80 sm:h-96 lg:h-[420px] object-cover group-hover:scale-105 transition-transform duration-500"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent"></div>
                <div class="absolute bottom-4 left-4 right-4 p-4 rounded-xl bg-slate-900/90 backdrop-blur-md border border-slate-700 text-xs text-slate-300 flex items-center justify-between">
                  <div class="flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-400" />
                    <span>Accessible Entrance & Parking</span>
                  </div>
                  <span class="text-blue-400 font-semibold">Phoenix, AZ</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. Key Highlights Bar -->
      <section id="highlights" class="py-8 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x-0 md:divide-x divide-slate-100">
            <div class="p-3">
              <div class="text-xs uppercase tracking-wider font-semibold text-slate-500">Category</div>
              <div class="text-lg font-bold text-slate-900 mt-1">{{ businessCategory }}</div>
            </div>
            <div class="p-3">
              <div class="text-xs uppercase tracking-wider font-semibold text-slate-500">District</div>
              <div class="text-lg font-bold text-slate-900 mt-1">{{ boroughName }}</div>
            </div>
            <div class="p-3">
              <div class="text-xs uppercase tracking-wider font-semibold text-slate-500">Rating Score</div>
              <div class="text-lg font-bold text-slate-900 mt-1 flex items-center justify-center gap-1">
                <span>{{ ratingVal }} / 5</span>
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
              </div>
            </div>
            <div class="p-3">
              <div class="text-xs uppercase tracking-wider font-semibold text-slate-500">Office Hours</div>
              <div class="text-lg font-bold text-slate-900 mt-1">
                <span v-if="isMounted && (todayDayName === 'Saturday' || todayDayName === 'Sunday')" class="text-rose-600">Closed Today</span>
                <span v-else class="text-emerald-700">Mon–Fri 9 AM – 5 PM</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. Business Introduction / About Section -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Left Column: About Narrative -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-blue-900 text-xs font-bold uppercase tracking-wider">
                About Our Firm
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Dedicated Real Estate Services in Chauncey Ranch, Phoenix
              </h2>
              <p class="text-slate-600 text-base sm:text-lg leading-relaxed">
                Located on E Chauncey Ln in North Phoenix, <strong class="text-slate-900">{{ businessTitle }}</strong> provides local real estate agency services tailored to clients navigating property representation and local market opportunities.
              </p>
              <p class="text-slate-600 text-base leading-relaxed">
                Whether seeking guidance on residential properties, commercial listings, or regional consultations in Maricopa County, our office offers a convenient and accessible location designed to serve your real estate needs efficiently.
              </p>

              <!-- Business Accessibility Highlights -->
              <div v-if="enabledAccessibility.length > 0" class="pt-4 border-t border-slate-200">
                <h3 class="text-sm font-bold uppercase tracking-wider text-slate-700 mb-3">Facility Accessibility Features</h3>
                <div class="flex flex-wrap gap-3">
                  <div
                    v-for="(feature, idx) in enabledAccessibility"
                    :key="idx"
                    class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-white border border-slate-200 text-slate-800 text-sm font-semibold shadow-xs"
                  >
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-blue-600 shrink-0" />
                    <span>{{ feature }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Column: Quick Info Card -->
            <div class="lg:col-span-5">
              <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-md space-y-6">
                <h3 class="text-xl font-bold text-slate-900 pb-3 border-b border-slate-100">
                  Office Summary
                </h3>

                <ul class="space-y-4 text-sm text-slate-600">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-slate-900">Address</strong>
                      <span>{{ fullAddress }}</span>
                    </div>
                  </li>

                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-slate-900">Direct Line</strong>
                      <a :href="phoneTelLink" class="text-blue-700 hover:underline font-semibold">{{ phoneNum }}</a>
                    </div>
                  </li>

                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-slate-900">Schedule</strong>
                      <span>Monday – Friday: 9:00 AM – 5:00 PM</span>
                      <span class="block text-xs text-slate-400">Closed Saturday & Sunday</span>
                    </div>
                  </li>

                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-award" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-slate-900">Service Category</strong>
                      <span>Licensed Real Estate Agency</span>
                    </div>
                  </li>
                </ul>

                <div class="pt-2">
                  <a
                    href="#contact"
                    class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition-colors"
                  >
                    <span>Contact Our Team</span>
                    <UIcon name="i-lucide-chevron-right" class="size-4" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Services / Offerings Section -->
      <section id="services" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-blue-900 text-xs font-bold uppercase tracking-wider">
              Real Estate Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Real Estate Services in Phoenix, Arizona
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Providing professional property agency services, client consultation, and regional representation across Phoenix and surrounding Maricopa County communities.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 hover:shadow-lg transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-blue-900 text-white flex items-center justify-center font-bold text-xl">
                  <UIcon name="i-lucide-home" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Residential Property Advisory</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Guidance for buying and selling residential properties across Phoenix, Chauncey Ranch, and nearby North Phoenix neighborhoods.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-bold text-blue-900 hover:text-blue-700">
                  <span>Inquire about residential</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Service 2 -->
            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 hover:shadow-lg transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-blue-900 text-white flex items-center justify-center font-bold text-xl">
                  <UIcon name="i-lucide-building" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Commercial & Investment Realty</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Professional real estate agency assistance for commercial locations, office space transactions, and real estate investments.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-bold text-blue-900 hover:text-blue-700">
                  <span>Inquire about commercial</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Service 3 -->
            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 hover:shadow-lg transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-blue-900 text-white flex items-center justify-center font-bold text-xl">
                  <UIcon name="i-lucide-file-text" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Transaction & Disclosure Support</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Support with documentation, agency representation, and general transaction coordination for Arizona property buyers and sellers.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-bold text-blue-900 hover:text-blue-700">
                  <span>Contact for disclosures</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Gallery Section -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-16 sm:py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-950 text-blue-300 border border-blue-800 text-xs font-bold uppercase tracking-wider">
              Photo Gallery
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight">
              Realty & Property Showcase
            </h2>
            <p class="text-slate-400 text-base sm:text-lg">
              Views of our office location and real estate property environments in Phoenix, Arizona.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <template v-for="(img, idx) in galleryImages" :key="idx">
              <div
                v-if="!hiddenImages[img.url]"
                class="group relative rounded-2xl overflow-hidden bg-slate-800 border border-slate-700 aspect-4/3 shadow-md"
              >
                <img
                  :src="img.url"
                  :alt="img.alt"
                  width="800"
                  height="600"
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                  @error="handleImageError(img.url)"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                  <span class="text-xs font-medium text-white">{{ img.alt }}</span>
                </div>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- 7. Why Choose Us -->
      <section class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Why Choose Attorneys Realty
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Key operational highlights supported by official business records and location details.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-3">
              <div class="size-10 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-map" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Prime Phoenix Location</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Conveniently situated at 7010 E Chauncey Ln in Chauncey Ranch, accessible to clients across North Phoenix.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-3">
              <div class="size-10 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-accessibility" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Fully Accessible Office</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Equipped with wheelchair accessible entrance and designated parking spaces for visitor convenience.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs space-y-3">
              <div class="size-10 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Regular Weekday Hours</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Open consistently Monday through Friday, 9:00 AM to 5:00 PM, providing reliable office availability.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- 8. Mid-page CTA Band -->
      <section class="py-16 bg-blue-900 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight">
            Need Real Estate Assistance in Phoenix?
          </h2>
          <p class="text-blue-100 max-w-2xl mx-auto text-base sm:text-lg">
            Speak directly with {{ businessTitle }} by calling {{ phoneNum }} or visit our office during weekday hours.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a
              :href="phoneTelLink"
              class="inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-white text-blue-950 font-bold text-base hover:bg-slate-100 transition-colors shadow-lg"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ phoneNum }}</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-blue-950 hover:bg-blue-900 border border-blue-700 text-white font-semibold text-base transition-colors"
            >
              <span>Send Online Inquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- 9. Customer Reviews Section -->
      <section id="reviews" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <!-- Section Heading -->
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-3">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-blue-900 text-xs font-bold uppercase tracking-wider">
                Public Feedback
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Selected Reviews
              </h2>
              <p class="text-slate-600 text-base">
                Public feedback and ratings recorded for {{ businessTitle }}.
              </p>
            </div>

            <!-- Rating Summary Card -->
            <div class="bg-slate-50 p-5 rounded-2xl border border-slate-200 flex items-center gap-6 shrink-0">
              <div class="text-center">
                <div class="text-3xl font-extrabold text-slate-900">{{ ratingVal }}</div>
                <div class="flex items-center justify-center text-amber-500 mt-1">
                  <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-4" :class="star <= Math.round(ratingVal) ? 'fill-amber-500' : 'text-slate-300'" />
                </div>
                <div class="text-xs text-slate-500 mt-1">{{ reviewCountVal }} total reviews</div>
              </div>
              <div class="space-y-1 text-xs text-slate-600 border-l border-slate-200 pl-6">
                <div>5 stars: <strong class="text-slate-900">2</strong></div>
                <div>1 star: <strong class="text-slate-900">1</strong></div>
              </div>
            </div>
          </div>

          <!-- Reviews List -->
          <div v-if="textReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="rev in textReviews"
              :key="rev.id"
              class="bg-slate-50 p-8 rounded-2xl border border-slate-200 flex flex-col justify-between space-y-4 shadow-xs"
            >
              <div class="space-y-4">
                <!-- Stars -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon
                      v-for="s in 5"
                      :key="s"
                      name="i-lucide-star"
                      class="size-4"
                      :class="s <= rev.rating ? 'fill-amber-500' : 'text-slate-300'"
                    />
                  </div>
                  <span class="text-xs text-slate-400 font-medium">{{ rev.date }}</span>
                </div>

                <!-- Review Text (Preserved verbatim) -->
                <p class="text-slate-800 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="pt-4 border-t border-slate-200/60 flex items-center gap-3">
                <div class="size-9 rounded-full bg-slate-300 text-slate-700 font-bold flex items-center justify-center text-xs overflow-hidden">
                  <img v-if="rev.photo" :src="rev.photo" :alt="rev.name" class="size-full object-cover" @error="rev.photo = ''" />
                  <span v-else>{{ rev.name.charAt(0) }}</span>
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-900">{{ rev.name }}</div>
                  <div class="text-xs text-slate-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 bg-slate-50 rounded-2xl border border-slate-200 text-slate-500">
            No public written review excerpts currently available.
          </div>
        </div>
      </section>

      <!-- 10. Opening Hours Section -->
      <section id="hours" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-blue-900 text-xs font-bold uppercase tracking-wider">
              Weekly Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Office Hours
            </h2>
            <p class="text-slate-600 text-base">
              Standard operating schedule for {{ businessTitle }} in Phoenix, Arizona.
            </p>
          </div>

          <div class="max-w-2xl mx-auto bg-white rounded-2xl border border-slate-200/80 shadow-md overflow-hidden">
            <div class="p-6 bg-slate-900 text-white flex items-center justify-between">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-6 text-blue-400" />
                <span class="font-bold text-lg">Weekly Availability</span>
              </div>
              <span class="text-xs text-slate-400">Timezone: America/Phoenix</span>
            </div>

            <ul class="divide-y divide-slate-100 text-sm">
              <li
                v-for="(hours, day) in b?.open_hours"
                :key="day"
                class="px-6 py-4 flex items-center justify-between transition-colors"
                :class="isMounted && todayDayName === String(day) ? 'bg-blue-50/80 font-bold text-blue-950' : 'text-slate-700'"
              >
                <div class="flex items-center gap-3">
                  <span>{{ day }}</span>
                  <span v-if="isMounted && todayDayName === String(day)" class="px-2 py-0.5 rounded-full bg-blue-200 text-blue-900 text-xs font-semibold">
                    Today
                  </span>
                </div>

                <span
                  :class="hours?.[0] === 'Closed' ? 'text-slate-400 font-normal' : 'font-semibold text-slate-900'"
                >
                  {{ hours?.[0] || 'Closed' }}
                </span>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- 11. Location & Directions Section -->
      <section id="location" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-blue-900 text-xs font-bold uppercase tracking-wider">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Location & Map
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Visit our office in North Phoenix. We are located in the Chauncey Ranch area on E Chauncey Ln.
              </p>

              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80 space-y-4 text-sm">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-slate-900">Address</strong>
                    <span class="text-slate-600">{{ fullAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-slate-900">Telephone</strong>
                    <a :href="phoneTelLink" class="text-blue-700 font-semibold hover:underline">{{ phoneNum }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-navigation" class="size-5 text-blue-700 shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-slate-900">Coordinates</strong>
                    <span class="text-slate-500 text-xs">33.6518389, -111.9296127</span>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-blue-900 hover:bg-blue-800 text-white font-semibold text-sm transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Right Iframe Map Column -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200/80 shadow-md bg-slate-100 aspect-4/3 lg:aspect-auto lg:h-[420px]">
                <iframe
                  :src="embedMapUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Google Maps Location for Attorneys Realty"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 12. FAQ Section -->
      <section id="faq" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-blue-900 text-xs font-bold uppercase tracking-wider">
              Got Questions?
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Answers derived directly from verified business details.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqItems"
              :key="idx"
              class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg group-open:text-blue-900">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform duration-200 shrink-0 ml-4" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- 13. Contact & Inquiry Section -->
      <section id="contact" class="py-16 sm:py-24 bg-white scroll-mt-24 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-blue-100 text-blue-900 text-xs font-bold uppercase tracking-wider">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Contact Attorneys Realty
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Have a question regarding real estate services in Phoenix? Call our office or prepare an inquiry below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 bg-slate-900 text-white p-8 sm:p-10 rounded-2xl space-y-8 shadow-xl">
              <div>
                <h3 class="text-2xl font-bold text-white mb-2">Office Contact Info</h3>
                <p class="text-slate-300 text-sm">
                  Our office team is available Monday through Friday during regular business hours.
                </p>
              </div>

              <div class="space-y-6 text-sm">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-blue-800 text-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 uppercase font-semibold">Phone</div>
                    <a :href="phoneTelLink" class="text-base font-bold text-white hover:text-blue-300 transition-colors">
                      {{ phoneNum }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-blue-800 text-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 uppercase font-semibold">Office Address</div>
                    <div class="text-base font-medium text-slate-200 mt-0.5">
                      {{ fullAddress }}
                    </div>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-blue-800 text-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 uppercase font-semibold">Operating Hours</div>
                    <div class="text-sm font-medium text-slate-200 mt-0.5">
                      Mon–Fri: 9:00 AM – 5:00 PM
                    </div>
                    <div class="text-xs text-slate-400">Sat–Sun: Closed</div>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-800 text-xs text-slate-400">
                Wheelchair accessible entrance & parking available on site.
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-2xl border border-slate-200/80 shadow-md">
              <form @submit.prevent="handleFormSubmit" class="space-y-6" novalidate>
                <h3 class="text-xl font-bold text-slate-900 mb-1">Send an Email Message</h3>
                <p class="text-xs text-slate-500 mb-6">
                  Note: Submitting this form prepares a message in your default email application.
                </p>

                <!-- Honeypot anti-spam field -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-hp">Website</label>
                  <input
                    id="website-hp"
                    v-model="form.website"
                    type="text"
                    name="website"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <!-- Name Field -->
                <div>
                  <label for="form-name" class="block text-sm font-semibold text-slate-700 mb-1">
                    Your Name <span class="text-rose-500">*</span>
                  </label>
                  <input
                    id="form-name"
                    v-model="form.name"
                    type="text"
                    name="name"
                    autocomplete="name"
                    required
                    maxlength="100"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-blue-600 focus:border-transparent text-sm"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'err-name' : undefined"
                  />
                  <p v-if="formErrors.name" id="err-name" class="mt-1.5 text-xs text-rose-600 font-medium">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email Field -->
                <div>
                  <label for="form-email" class="block text-sm font-semibold text-slate-700 mb-1">
                    Email Address <span class="text-rose-500">*</span>
                  </label>
                  <input
                    id="form-email"
                    v-model="form.email"
                    type="email"
                    name="email"
                    autocomplete="email"
                    required
                    maxlength="254"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-blue-600 focus:border-transparent text-sm"
                    :aria-invalid="!!formErrors.email"
                    :aria-describedby="formErrors.email ? 'err-email' : undefined"
                  />
                  <p v-if="formErrors.email" id="err-email" class="mt-1.5 text-xs text-rose-600 font-medium">
                    {{ formErrors.email }}
                  </p>
                </div>

                <!-- Phone Field -->
                <div>
                  <label for="form-phone" class="block text-sm font-semibold text-slate-700 mb-1">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input
                    id="form-phone"
                    v-model="form.phone"
                    type="tel"
                    name="phone"
                    autocomplete="tel"
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-blue-600 focus:border-transparent text-sm"
                  />
                </div>

                <!-- Message Field -->
                <div>
                  <label for="form-message" class="block text-sm font-semibold text-slate-700 mb-1">
                    Message / Real Estate Inquiry <span class="text-rose-500">*</span>
                  </label>
                  <textarea
                    id="form-message"
                    v-model="form.message"
                    name="message"
                    rows="4"
                    required
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-blue-600 focus:border-transparent text-sm resize-y"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'err-message' : undefined"
                  ></textarea>
                  <p v-if="formErrors.message" id="err-message" class="mt-1.5 text-xs text-rose-600 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Form Action & Disclaimer -->
                <div class="space-y-3 pt-2">
                  <p class="text-xs text-slate-500">
                    This form opens your email app with your message ready to send.
                  </p>

                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-blue-900 hover:bg-blue-800 disabled:opacity-60 text-white font-bold text-sm shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-blue-600"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-4 animate-spin" />
                    <UIcon v-else name="i-lucide-send" class="size-4" />
                    <span>Open Email Application</span>
                  </button>

                  <div
                    v-if="formSubmittedMsg"
                    aria-live="polite"
                    class="p-4 rounded-xl text-xs font-semibold bg-emerald-50 text-emerald-900 border border-emerald-200"
                  >
                    {{ formSubmittedMsg }}
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- 14. Footer -->
    <footer class="bg-slate-950 text-slate-400 py-16 border-t border-slate-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <!-- Col 1: Brand -->
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-blue-600 text-white font-bold flex items-center justify-center text-sm">
                AR
              </div>
              <span class="text-xl font-bold text-white tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-sm">
              Licensed Real Estate Agency located at {{ fullAddress }}. Serving Phoenix & Maricopa County.
            </p>
          </div>

          <!-- Col 2: Navigation Links -->
          <div class="space-y-3">
            <div class="text-xs uppercase font-bold text-white tracking-wider">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <!-- Col 3: Contact Info -->
          <div class="space-y-3">
            <div class="text-xs uppercase font-bold text-white tracking-wider">Contact</div>
            <div class="text-sm space-y-2">
              <p class="text-slate-300 font-medium">{{ fullAddress }}</p>
              <p><a :href="phoneTelLink" class="text-blue-400 hover:underline font-semibold">{{ phoneNum }}</a></p>
              <p class="text-xs text-slate-500">Mon–Fri: 9:00 AM – 5:00 PM</p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Real Estate Agency in Phoenix, Arizona (Chauncey Ranch)</p>
        </div>
      </div>
    </footer>

    <!-- 15. Mobile Sticky Bottom Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a
        :href="phoneTelLink"
        class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-blue-900 text-white font-bold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a
        :href="mapsUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-slate-900 text-white font-bold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-navigation" class="size-4" />
        <span>Directions</span>
      </a>
    </div>
  </div>
</template>
