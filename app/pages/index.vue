<script setup lang="ts">
/**
 * Law Firm Pakistan - Official Landing Page
 * Built with Nuxt 4, Tailwind v4, and Nuxt UI.
 * 
 * Business: Professional Legal Services in Lahore, Pakistan.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback to local data if needed (merged with rawData)
const b = computed(() => {
  const d = rawData.value || {}
  return d
})

// --- Defensive Helpers ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const businessName = computed(() => cleanString(b.value?.title) || 'Law Firm Pakistan')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Law Firm')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))
const address = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough))

// Coordinates handling
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

// --- SEO & Metadata ---
const seoTitle = computed(() => `${businessName.value} | Professional ${businessCategory.value} in ${city.value}`)
const seoDesc = computed(() => `Dedicated legal assistance in ${city.value}. ${businessName.value} offers professional legal help with a ${rating.value} star rating. Located in ${borough.value || city.value}.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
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

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country,
    },
    geo: (lat.value && lng.value) ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    telephone: phoneNumber.value,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value || 1
    } : undefined
  })
])

// --- State Management ---
const isMenuOpen = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const isMounted = ref(false)

const form = reactive({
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

onMounted(() => {
  isMounted.value = true
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// --- Form Logic ---
function validateForm() {
  let valid = true
  errors.name = !form.name.trim() ? 'Name is required' : ''
  errors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email is required' : ''
  errors.message = form.message.length < 10 ? 'Message must be at least 10 characters' : ''
  
  if (errors.name || errors.email || errors.message) valid = false
  return valid
}

function handleContactSubmit() {
  if (form.website) {
    // Honeypot hit - simulate success silently
    contactStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  contactStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@example.com' // Fallback
  const subject = `Enquiry from ${form.name} | Law Firm Pakistan`
  const body = `Name: ${form.name}
Email: ${form.email}
Phone: ${form.phone || 'Not provided'}

Message:
${form.message}`

  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  window.location.href = mailtoUrl
  contactStatus.value = 'success'
}

// --- Dynamic Content ---
const reviews = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list.filter(r => cleanString(r.Description || r.text_original)).slice(0, 6)
})

const services = [
  { title: 'Legal Consultation', desc: 'Expert guidance on Pakistani law and regulatory frameworks.', icon: 'i-lucide-gavel' },
  { title: 'Corporate Law', desc: 'Professional legal support for businesses and commercial entities.', icon: 'i-lucide-building-2' },
  { title: 'Dedicated Representation', desc: 'Professional lawyers committed to your specific legal requirements.', icon: 'i-lucide-shield-check' },
  { title: 'Legal Documentation', desc: 'Precise drafting and review of contracts, deeds, and legal papers.', icon: 'i-lucide-file-text' }
]

const faqs = computed(() => {
  const q = [
    { label: 'Where is Law Firm Pakistan located?', content: `We are located at ${address.value || 'Lower Mall, Lahore'}.` },
    { label: 'How can I contact the firm?', content: `You can reach us by phone at ${phoneNumber.value || 'our office'} or through the contact form on this page.` },
    { label: 'Do you offer professional legal help?', content: 'Yes, our team consists of dedicated professional lawyers specialized in various aspects of law.' }
  ]
  if (rating.value) q.push({ label: 'What is your current rating?', content: `We are proud to have a ${rating.value}/5 rating based on ${reviewCount.value} client reviews.` })
  return q
})

const images = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  if (imgs.length === 0 && b.value?.thumbnail) imgs.push(b.value.thumbnail)
  return imgs.slice(0, 9)
})

const directionsUrl = computed(() => {
  if (lat.value && lng.value) return `https://www.google.com/maps/dir/?api=1&destination=${lat.value},${lng.value}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address.value)}`
})

// Brand Colors
const brandStyles = {
  '--brand': '#1e3a8a',
  '--brand-dark': '#1e293b',
  '--brand-soft': '#eff6ff',
  '--brand-ink': '#1e3a8a'
}
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    
    <!-- Skip to content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center">
          <a href="#" class="text-xl font-bold tracking-tight text-(--brand-ink)">
            {{ businessName }}
          </a>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center space-x-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton :to="directionsUrl" target="_blank" color="primary" class="bg-(--brand) hover:bg-(--brand-dark)">
            Get Directions
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <div class="md:hidden">
          <button 
            @click="isMenuOpen = !isMenuOpen"
            class="p-2 rounded-md text-slate-600 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu"
          >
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 px-4 pt-2 pb-6 space-y-1">
          <a href="#about" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium border-b border-slate-50">About</a>
          <a href="#services" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium border-b border-slate-50">Services</a>
          <a href="#reviews" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium border-b border-slate-50">Reviews</a>
          <a href="#contact" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium">Contact</a>
          <div class="pt-4 px-3">
            <UButton block size="lg" :to="`tel:${phoneNumber}`" class="bg-(--brand)">Call Now</UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative bg-slate-50 py-16 lg:py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:grid lg:grid-cols-2 lg:gap-12 items-center">
            <div class="text-center lg:text-left space-y-8">
              <UBadge v-if="rating" color="primary" variant="soft" class="text-(--brand-ink) bg-(--brand-soft)">
                <UIcon name="i-lucide-star" class="mr-1" />
                {{ rating }} Rating from {{ reviewCount }} Clients
              </UBadge>
              
              <h1 class="text-4xl lg:text-6xl font-extrabold tracking-tight text-slate-900 leading-tight text-balance">
                Professional Legal Representation in {{ city }}
              </h1>
              
              <p class="text-lg text-slate-600 max-w-xl mx-auto lg:mx-0 text-pretty">
                Dedicated professional lawyers providing expert legal help in Lahore. We are committed to integrity, excellence, and achieving the best outcomes for our clients.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton size="xl" :to="`tel:${phoneNumber}`" class="bg-(--brand) hover:bg-(--brand-dark) px-8">
                  Call {{ phoneNumber }}
                </UButton>
                <UButton size="xl" variant="outline" href="#contact" class="border-(--brand) text-(--brand-ink) hover:bg-(--brand-soft)">
                  Consult an Expert
                </UButton>
              </div>
            </div>

            <div class="mt-12 lg:mt-0 relative">
              <div v-if="images[0]" class="rounded-2xl overflow-hidden shadow-2xl bg-slate-200 aspect-video lg:aspect-square">
                <img 
                  :src="images[0]" 
                  :alt="businessName" 
                  class="w-full h-full object-cover" 
                  loading="eager" 
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).style.display = 'none'"
                />
              </div>
              <div v-else class="rounded-2xl bg-slate-200 aspect-video lg:aspect-square flex items-center justify-center p-8">
                <UIcon name="i-lucide-scale" class="size-24 text-slate-400 opacity-20" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-slate-100 py-8 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div v-if="rating">
              <p class="text-2xl font-bold text-slate-900">{{ rating }}/5</p>
              <p class="text-sm text-slate-500 uppercase tracking-wider">Top Rated</p>
            </div>
            <div>
              <p class="text-2xl font-bold text-slate-900">Lahore</p>
              <p class="text-sm text-slate-500 uppercase tracking-wider">Local Presence</p>
            </div>
            <div>
              <p class="text-2xl font-bold text-slate-900">Expertise</p>
              <p class="text-sm text-slate-500 uppercase tracking-wider">Professional Help</p>
            </div>
            <div>
              <p class="text-2xl font-bold text-slate-900">Dedicated</p>
              <p class="text-sm text-slate-500 uppercase tracking-wider">Client Focused</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 lg:py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-center lg:gap-16">
            <div class="lg:w-1/2">
              <h2 class="text-3xl font-bold text-slate-900 mb-6">About {{ businessName }}</h2>
              <div class="prose prose-slate lg:prose-lg text-slate-600">
                <p>
                  {{ b?.description || 'Located in the heart of Lahore, Law Firm Pakistan is a place for comprehensive legal help. We pride ourselves on having a team of dedicated professional lawyers who bring years of experience to every case.' }}
                </p>
                <p class="mt-4">
                  Whether you require corporate legal support or personal representation, we focus on providing clear, actionable advice tailored to the unique legal landscape of Pakistan.
                </p>
              </div>
              
              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 mt-1 mr-3 shrink-0" />
                  <span class="text-slate-700">Dedicated Professionals</span>
                </div>
                <div class="flex items-start">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 mt-1 mr-3 shrink-0" />
                  <span class="text-slate-700">Transparent Communication</span>
                </div>
                <div class="flex items-start">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 mt-1 mr-3 shrink-0" />
                  <span class="text-slate-700">Comprehensive Legal Support</span>
                </div>
                <div class="flex items-start">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 mt-1 mr-3 shrink-0" />
                  <span class="text-slate-700">Lahore-Based Expertise</span>
                </div>
              </div>
            </div>
            
            <div class="mt-12 lg:mt-0 lg:w-1/2 grid grid-cols-2 gap-4">
              <div v-for="(img, idx) in images.slice(1, 3)" :key="idx" class="rounded-xl overflow-hidden aspect-3/4 shadow-lg bg-slate-100">
                <img :src="img" :alt="`${businessName} Image ${idx+1}`" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
              </div>
              <div v-if="images.length < 2" class="col-span-2 rounded-xl bg-(--brand-soft) p-8 flex flex-col justify-center border border-(--brand-soft)">
                <blockquote class="text-xl italic text-(--brand-ink) font-medium">
                  "A place for legal help with dedicated professional lawyers."
                </blockquote>
                <cite class="mt-4 block text-sm font-semibold text-slate-500">— Mujtaba Albasit</cite>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 lg:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl lg:text-4xl font-bold text-slate-900 mb-4">Our Legal Offerings</h2>
            <p class="text-lg text-slate-600">Focused expertise across key areas of law to serve your business and personal needs.</p>
          </div>
          
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section (if images exist) -->
      <section v-if="images.length > 2" class="py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Firm Gallery</h2>
          <div class="grid grid-cols-2 lg:grid-cols-3 gap-4">
            <div v-for="(img, i) in images" :key="i" class="relative group aspect-square rounded-xl overflow-hidden bg-slate-100">
              <img 
                :src="img" 
                :alt="`Gallery image ${i+1}`" 
                class="w-full h-full object-cover transition duration-500 group-hover:scale-105" 
                loading="lazy" 
                referrerpolicy="no-referrer" 
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-16 lg:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-4">Client Feedback</h2>
              <p class="text-lg text-slate-600">Hear from those we've had the privilege of representing.</p>
            </div>
            <div v-if="rating" class="flex items-center gap-4 bg-white p-4 rounded-xl shadow-xs border border-slate-100">
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900">{{ rating }}</div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-4 fill-current" />
                </div>
              </div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div class="text-slate-500 text-sm">Based on <br/>{{ reviewCount }} reviews</div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100">
              <div class="flex items-center mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="md"
                  class="bg-(--brand-soft) text-(--brand-ink)"
                />
                <div class="ml-4">
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-4 fill-current" />
              </div>
              <p class="text-slate-600 italic">"{{ review.Description || review.text_original }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section v-if="faqs.length >= 3" class="py-16 lg:py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <UAccordion 
              :items="faqs" 
              color="primary"
              variant="soft"
              class="border border-slate-100 rounded-xl overflow-hidden"
            />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-16 lg:py-24 bg-slate-900 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16">
            
            <!-- Contact Info -->
            <div class="text-white space-y-12">
              <div>
                <h2 class="text-3xl lg:text-4xl font-bold mb-6">Get in Touch</h2>
                <p class="text-slate-400 text-lg">Contact our office for professional legal consultation and representation.</p>
              </div>

              <div class="space-y-8">
                <div class="flex items-start">
                  <div class="size-12 rounded-lg bg-white/10 flex items-center justify-center mr-6 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-white" />
                  </div>
                  <div>
                    <p class="text-sm font-medium text-slate-400 uppercase tracking-widest">Call Us</p>
                    <a :href="`tel:${phoneNumber}`" class="text-xl font-bold hover:text-(--brand-soft) transition-colors">{{ phoneNumber }}</a>
                  </div>
                </div>

                <div class="flex items-start">
                  <div class="size-12 rounded-lg bg-white/10 flex items-center justify-center mr-6 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-white" />
                  </div>
                  <div>
                    <p class="text-sm font-medium text-slate-400 uppercase tracking-widest">Visit Office</p>
                    <p class="text-xl font-bold leading-tight">{{ address || 'Lower Mall, Lahore' }}</p>
                    <a :href="directionsUrl" target="_blank" class="text-sm text-blue-400 hover:underline mt-2 inline-block">Get Directions</a>
                  </div>
                </div>

                <div class="flex items-start">
                  <div class="size-12 rounded-lg bg-white/10 flex items-center justify-center mr-6 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6 text-white" />
                  </div>
                  <div>
                    <p class="text-sm font-medium text-slate-400 uppercase tracking-widest">Office Hours</p>
                    <p class="text-xl font-bold">Contact for Appointment</p>
                  </div>
                </div>
              </div>

              <!-- Map Fallback -->
              <div v-if="lat && lng" class="rounded-2xl overflow-hidden h-64 bg-slate-800 border border-white/5">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/view?key=YOUR_API_KEY_IS_NOT_NEEDED_FOR_EMBED_V1&center=${lat},${lng}&zoom=15`"
                  allowfullscreen
                  loading="lazy"
                ></iframe>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="mt-12 lg:mt-0 bg-white rounded-3xl p-8 lg:p-12 shadow-2xl">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8">Tell us about your legal needs and our team will get back to you.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition"
                      :class="{'border-red-500': errors.name}"
                    />
                    <p v-if="errors.name" class="text-xs text-red-500" aria-live="polite">{{ errors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition"
                      :class="{'border-red-500': errors.email}"
                    />
                    <p v-if="errors.email" class="text-xs text-red-500" aria-live="polite">{{ errors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Your Message *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    rows="4" 
                    required 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition resize-none"
                    :class="{'border-red-500': errors.message}"
                  ></textarea>
                  <p v-if="errors.message" class="text-xs text-red-500" aria-live="polite">{{ errors.message }}</p>
                </div>

                <div class="pt-2">
                  <p class="text-xs text-slate-400 mb-4">This form opens your email app with your message ready to send.</p>
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    class="bg-(--brand) hover:bg-(--brand-dark)"
                    :loading="contactStatus === 'sending'"
                    :disabled="contactStatus === 'success'"
                  >
                    {{ contactStatus === 'success' ? 'Email App Opened' : 'Open Email Application' }}
                  </UButton>
                </div>

                <div v-if="contactStatus === 'success'" class="p-4 bg-emerald-50 text-emerald-800 rounded-xl text-sm" aria-live="polite">
                  Your email app should have opened. If it did not, please contact us directly at {{ b?.emails?.[0] || phoneNumber }}.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-100 py-12 lg:py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row justify-between gap-12">
          <div class="max-w-md">
            <div class="text-2xl font-bold text-(--brand-ink) mb-6">{{ businessName }}</div>
            <p class="text-slate-500 mb-6">Professional legal firm in Lahore providing dedicated help for complex legal issues.</p>
            <div class="flex gap-4">
              <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="size-10 rounded-full bg-white border border-slate-200 flex items-center justify-center hover:bg-(--brand-soft) transition-colors" aria-label="Call Us">
                <UIcon name="i-lucide-phone" class="size-5 text-slate-600" />
              </a>
              <a :href="directionsUrl" target="_blank" class="size-10 rounded-full bg-white border border-slate-200 flex items-center justify-center hover:bg-(--brand-soft) transition-colors" aria-label="Location">
                <UIcon name="i-lucide-map-pin" class="size-5 text-slate-600" />
              </a>
            </div>
          </div>

          <div class="grid grid-cols-2 gap-x-12 gap-y-8">
            <div>
              <h4 class="font-bold text-slate-900 mb-4">Links</h4>
              <ul class="space-y-3 text-slate-500 text-sm">
                <li><a href="#about" class="hover:text-(--brand-ink)">About Us</a></li>
                <li><a href="#services" class="hover:text-(--brand-ink)">Our Services</a></li>
                <li><a href="#reviews" class="hover:text-(--brand-ink)">Client Reviews</a></li>
                <li><a href="#contact" class="hover:text-(--brand-ink)">Contact</a></li>
              </ul>
            </div>
            <div>
              <h4 class="font-bold text-slate-900 mb-4">Location</h4>
              <p class="text-slate-500 text-sm max-w-[150px]">{{ address || city }}</p>
            </div>
          </div>
        </div>
        
        <div class="mt-16 pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-slate-400 text-xs">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div v-if="rating" class="flex items-center gap-2 text-xs text-slate-400">
            <span>Verified Rating</span>
            <div class="flex text-amber-400">
              <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(rating) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-3 fill-current" />
            </div>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[env(safe-area-inset-bottom)] flex gap-3 shadow-2xl">
      <UButton block size="lg" :to="`tel:${phoneNumber}`" class="flex-1 bg-(--brand)">
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call
      </UButton>
      <UButton block size="lg" variant="soft" :to="directionsUrl" target="_blank" class="flex-1 bg-(--brand-soft) text-(--brand-ink)">
        <UIcon name="i-lucide-map" class="mr-2" />
        Map
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom transitions and scroll margins */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Neutral scrollbar */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
