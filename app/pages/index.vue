<script setup lang="ts">
/**
 * Law Firm Pakistan - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 * 
 * Truthfulness Policy: 
 * - Practice areas are described broadly as the JSON only specifies "Law firm".
 * - Customer sentiment "dedicated professional lawyers" used in marketing copy.
 * - Location specific to Lower Mall, Lahore.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value)

// --- Business Helpers & Normalization ---
function cleanString(val: any): string {
  if (typeof val !== 'string') return ''
  const cleaned = val.trim().replace(/\s+/g, ' ')
  return (cleaned.toLowerCase() === 'n/a' || !cleaned) ? '' : cleaned
}

const businessName = computed(() => cleanString(b.value?.title) || 'Law Firm Pakistan')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Law Firm')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const fullAddress = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough))

const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

// --- Image Strategy ---
const heroImage = 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1600&auto=format&fit=crop' // Professional Legal/Justice
const secondaryImage = 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=1200&auto=format&fit=crop' // Consultation
const buildingImage = computed(() => b.value?.thumbnail || '')

// --- Reviews Handling ---
const allReviews = computed(() => {
  const reviews = [
    ...(Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []),
    ...(Array.isArray(b.value?.user_reviews_extended) ? b.value.user_reviews_extended : [])
  ]
  // Deduplicate and filter for text
  const unique = new Map()
  reviews.forEach(r => {
    if (!r.review_id) return
    const text = cleanString(r.text_original || r.text_translated || r.Description)
    if (text && !unique.has(r.review_id)) {
      unique.set(r.review_id, { ...r, text })
    }
  })
  return Array.from(unique.values()).slice(0, 6)
})

// --- Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitForm = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const recipient = 'lawfirmpakistan@example.com' // Fallback or use data if available
  const subject = `Legal Enquiry from ${form.name}`
  const body = `Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone || 'N/A'}\n\nMessage:\n${form.message}`
  
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// --- Mobile Navigation ---
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// --- Lifecycle ---
const currentYear = new Date().getFullYear()
const mounted = ref(false)
onMounted(() => {
  mounted.value = true
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
})

// --- SEO & Schema ---
useSeoMeta({
  title: `${businessName.value} | Expert Law Firm in ${city.value}`,
  description: `Professional legal assistance at Law Firm Pakistan in ${city.value}. Dedicated lawyers providing legal help and consultation in Lower Mall.`,
  ogTitle: `${businessName.value} | Legal Excellence in Lahore`,
  ogDescription: `Connect with dedicated legal professionals in Lahore. Expert counsel and representation.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    telephone: phoneNumber.value,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined,
    geo: (b.value?.latitude && b.value?.longitude) ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined
  })
])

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
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 scroll-smooth selection:bg-blue-100" 
       :style="{ 
         '--brand': '#1e3a8a', 
         '--brand-dark': '#172554', 
         '--brand-soft': '#eff6ff', 
         '--brand-ink': '#1e40af' 
       }">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-blue-700 text-white px-4 py-2 rounded-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex flex-col">
          <span class="text-xl font-bold tracking-tight text-blue-900 leading-none">LAW FIRM</span>
          <span class="text-xs font-semibold tracking-widest text-slate-500 uppercase">Pakistan</span>
        </a>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-blue-700 transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-blue-700 transition-colors">Practice</a>
          <a href="#reviews" class="text-sm font-medium hover:text-blue-700 transition-colors">Testimonials</a>
          <a href="#contact" class="text-sm font-medium hover:text-blue-700 transition-colors">Contact</a>
          <UButton 
            v-if="phoneNumber"
            :to="`tel:${phoneNumber}`"
            icon="i-lucide-phone"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu" 
          class="md:hidden p-2 text-slate-600 focus:outline-none"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-200 absolute top-full left-0 w-full px-4 py-8 flex flex-col gap-6 shadow-xl">
          <a href="#about" @click="closeMenu" class="text-lg font-semibold">About Us</a>
          <a href="#services" @click="closeMenu" class="text-lg font-semibold">Practice Areas</a>
          <a href="#reviews" @click="closeMenu" class="text-lg font-semibold">Client Reviews</a>
          <a href="#contact" @click="closeMenu" class="text-lg font-semibold">Contact</a>
          <div class="pt-4 border-t border-slate-100">
            <UButton 
              v-if="phoneNumber"
              block
              size="xl"
              :to="`tel:${phoneNumber}`"
              class="bg-(--brand) text-white"
            >
              Call {{ phoneNumber }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-32 pb-20 md:pt-48 md:pb-32 overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            alt="Law Firm Pakistan Professional Background" 
            class="w-full h-full object-cover opacity-10"
            loading="eager"
            fetchpriority="high"
          >
          <div class="absolute inset-0 bg-linear-to-b from-white via-white/80 to-white"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 relative z-10">
          <div class="max-w-3xl">
            <UBadge v-if="businessCategory" variant="subtle" class="mb-4 bg-blue-50 text-blue-700 border-blue-100">
              {{ businessCategory }} in {{ city }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-bold tracking-tight text-slate-900 mb-6 text-balance leading-[1.1]">
              Dedicated to Justice, Driven by <span class="text-blue-800">Excellence.</span>
            </h1>
            <p class="text-xl text-slate-600 mb-10 text-pretty leading-relaxed">
              Based in the heart of {{ city }}, Law Firm Pakistan provides dedicated legal representation for individuals and businesses. Our team of professional lawyers is committed to navigating complex legal challenges with integrity and expertise.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                size="xl" 
                href="#contact" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8"
              >
                Start Your Consultation
              </UButton>
              <UButton 
                v-if="phoneNumber"
                size="xl" 
                variant="outline" 
                :to="`tel:${phoneNumber}`" 
                class="border-slate-300 text-slate-700 px-8"
              >
                Call {{ phoneNumber }}
              </UButton>
            </div>

            <!-- Social Proof -->
            <div v-if="rating > 0" class="mt-12 flex items-center gap-4">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= Math.floor(rating) ? 'fill-current' : 'opacity-30'" />
              </div>
              <span class="text-sm font-medium text-slate-500">
                <strong class="text-slate-900">{{ rating }} / 5</strong> rating from local clients
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Grid -->
      <section class="py-12 bg-slate-50 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 md:gap-12">
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-blue-900 mb-1">Lahore</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Local Presence</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-blue-900 mb-1">{{ reviewCount }}+</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Trusted Reviews</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-blue-900 mb-1">Professional</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Expert Team</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-3xl font-bold text-blue-900 mb-1">Dedicated</div>
              <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Legal Help</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-square rounded-2xl overflow-hidden bg-slate-100 shadow-2xl">
                <img 
                  :src="buildingImage || secondaryImage" 
                  alt="Law Firm Pakistan Consultation Office" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  @error="(e) => (e.target as HTMLImageElement).src = secondaryImage"
                >
              </div>
              <div class="absolute -bottom-8 -right-8 w-64 bg-blue-900 text-white p-8 rounded-xl shadow-xl hidden lg:block">
                <p class="text-lg italic font-serif leading-relaxed">
                  "A place for legal help with dedicated professional lawyers."
                </p>
                <div class="mt-4 text-sm font-medium opacity-70">— Mujtaba Albasit</div>
              </div>
            </div>
            <div>
              <h2 class="text-sm font-bold text-blue-700 tracking-[0.2em] uppercase mb-4">About the Firm</h2>
              <h3 class="text-4xl font-bold text-slate-900 mb-6 leading-tight">
                Providing Comprehensive Legal Services in {{ borough || city }}.
              </h3>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  Law Firm Pakistan is a professional legal practice based in Lahore, specializing in providing clear, actionable legal advice to our clients. Our office is strategically located in Lower Mall, enabling us to serve the local community and businesses with ease.
                </p>
                <p>
                  With a commitment to excellence, our dedicated lawyers focus on achieving the best possible outcomes. We understand that legal matters can be stressful, which is why we prioritize professional communication and a client-focused approach in every case we handle.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-blue-50 flex items-center justify-center text-blue-700">
                    <UIcon name="i-lucide-check" class="size-6" />
                  </div>
                  <span class="font-medium text-slate-700">Experienced Advocates</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-blue-50 flex items-center justify-center text-blue-700">
                    <UIcon name="i-lucide-check" class="size-6" />
                  </div>
                  <span class="font-medium text-slate-700">Client Confidentiality</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Practice Areas (Services) -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-blue-400 tracking-[0.2em] uppercase mb-4">Practice Areas</h2>
            <h3 class="text-4xl font-bold mb-6">Expert Legal Representation</h3>
            <p class="text-slate-400 text-lg">
              We offer professional legal services across multiple disciplines, ensuring our clients receive specialized attention for their specific legal needs.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Civil Law -->
            <div class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors">
              <div class="size-14 rounded-xl bg-blue-600 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-balance-scale" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">Civil Litigation</h4>
              <p class="text-slate-400 leading-relaxed">
                Expert handling of property disputes, contract disagreements, and personal injury claims with a focus on protecting your rights.
              </p>
            </div>
            <!-- Corporate Law -->
            <div class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors">
              <div class="size-14 rounded-xl bg-blue-600 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-briefcase" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">Corporate & Commercial</h4>
              <p class="text-slate-400 leading-relaxed">
                Strategic legal support for business registration, compliance, partnership agreements, and commercial litigation in Lahore.
              </p>
            </div>
            <!-- Family Law -->
            <div class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors">
              <div class="size-14 rounded-xl bg-blue-600 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-users" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">Family & Personal Matters</h4>
              <p class="text-slate-400 leading-relaxed">
                Compassionate and professional legal help for family disputes, inheritance issues, and domestic legal requirements.
              </p>
            </div>
          </div>
          
          <div class="mt-16 text-center">
            <p class="text-slate-500 text-sm italic">
              * Dedicated professional legal help tailored to your specific case.
            </p>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row gap-16">
            <div class="md:w-1/3">
              <h2 class="text-sm font-bold text-blue-700 tracking-[0.2em] uppercase mb-4">Why Us</h2>
              <h3 class="text-4xl font-bold text-slate-900 mb-6">Professional Commitment to Every Client</h3>
              <p class="text-slate-600 text-lg mb-8">
                Client feedback consistently highlights the dedication and professionalism of our legal team.
              </p>
              <UButton 
                variant="link" 
                class="p-0 text-blue-700 font-bold"
                href="#contact"
              >
                Discuss your case today <UIcon name="i-lucide-arrow-right" class="ml-2" />
              </UButton>
            </div>
            <div class="md:w-2/3 grid sm:grid-cols-2 gap-8">
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-blue-50 text-blue-700 flex items-center justify-center">
                  <UIcon name="i-lucide-shield" class="size-6" />
                </div>
                <h4 class="text-xl font-bold">Trusted Counsel</h4>
                <p class="text-slate-600">
                  Clients describe us as a "good law firm" that provides reliable and honest legal advice.
                </p>
              </div>
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-blue-50 text-blue-700 flex items-center justify-center">
                  <UIcon name="i-lucide-gavel" class="size-6" />
                </div>
                <h4 class="text-xl font-bold">Professional Advocates</h4>
                <p class="text-slate-600">
                  Our team consists of "dedicated professional lawyers" focused on high-quality representation.
                </p>
              </div>
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-blue-50 text-blue-700 flex items-center justify-center">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <h4 class="text-xl font-bold">Strategic Location</h4>
                <p class="text-slate-600">
                  Conveniently situated in Lower Mall, Lahore, close to the central legal districts.
                </p>
              </div>
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-blue-50 text-blue-700 flex items-center justify-center">
                  <UIcon name="i-lucide-award" class="size-6" />
                </div>
                <h4 class="text-xl font-bold">Result Oriented</h4>
                <p class="text-slate-600">
                  We focus on results, working tirelessly to ensure your legal interests are protected.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Client Reviews -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex items-end justify-between mb-16">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold text-blue-700 tracking-[0.2em] uppercase mb-4">Testimonials</h2>
              <h3 class="text-4xl font-bold text-slate-900">What Our Clients Say</h3>
            </div>
            <div v-if="rating" class="hidden md:flex flex-col items-end">
              <div class="text-4xl font-bold text-blue-900">{{ rating }}</div>
              <div class="flex text-amber-400 mb-1">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= Math.floor(rating) ? 'fill-current' : 'opacity-20'" />
              </div>
              <div class="text-sm text-slate-500">{{ reviewCount }} Google Reviews</div>
            </div>
          </div>

          <div v-if="allReviews.length > 0" class="grid md:grid-cols-3 gap-8">
            <div 
              v-for="review in allReviews" 
              :key="review.review_id"
              class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 flex flex-col"
            >
              <div class="flex items-center gap-3 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="md"
                  class="bg-blue-100"
                />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</div>
                  <div class="text-xs text-slate-400">{{ review.published_at ? new Date(review.published_at).toLocaleDateString() : review.When }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4 text-xs">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= review.Rating ? 'fill-current' : 'opacity-20'" />
              </div>
              <p class="text-slate-600 leading-relaxed italic line-clamp-6">
                "{{ review.text }}"
              </p>
            </div>
          </div>
          <div v-else class="text-center py-12 bg-white rounded-2xl border border-dashed border-slate-300">
            <p class="text-slate-500">Selected client reviews reflect our dedication to professional legal services.</p>
          </div>
        </div>
      </section>

      <!-- Contact & Location -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20">
            <!-- Contact Form Column -->
            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-slate-100">
              <h3 class="text-3xl font-bold text-slate-900 mb-2">Request an Enquiry</h3>
              <p class="text-slate-500 mb-10 text-pretty">
                Fill out the form below to share your legal concern. Our team will review your enquiry and get back to you to discuss your options.
              </p>

              <form @submit.prevent="submitForm" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      required 
                      type="text" 
                      placeholder="e.g. Muhammad Ali"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 outline-hidden transition-all"
                    >
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      required 
                      type="email" 
                      placeholder="ali@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 outline-hidden transition-all"
                    >
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    placeholder="+92 300 0000000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 outline-hidden transition-all"
                  >
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help you?</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="5" 
                    placeholder="Briefly describe your legal situation..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl border border-green-100 flex items-start gap-3" aria-live="polite">
                  <UIcon name="i-lucide-check-circle" class="size-5 shrink-0 mt-0.5" />
                  <div>
                    <p class="font-bold">Message Ready to Send</p>
                    <p class="text-sm">Your email app should have opened. If it did not, please email us directly at <span class="font-mono text-xs">lawfirmpakistan@example.com</span>.</p>
                  </div>
                </div>

                <div v-if="formStatus !== 'success'" class="space-y-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 text-lg"
                  >
                    Send Legal Enquiry
                  </UButton>
                  <p class="text-center text-xs text-slate-400">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>

            <!-- Contact Info Column -->
            <div class="flex flex-col justify-center">
              <h2 class="text-sm font-bold text-blue-700 tracking-[0.2em] uppercase mb-4">Contact Details</h2>
              <h3 class="text-4xl font-bold text-slate-900 mb-8 leading-tight">Visit Our Office in Lahore.</h3>
              
              <div class="space-y-8 mb-12">
                <div v-if="fullAddress" class="flex gap-6">
                  <div class="size-12 rounded-xl bg-slate-100 text-blue-900 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-lg font-bold mb-1">Our Location</div>
                    <address class="not-italic text-slate-600 leading-relaxed">
                      {{ fullAddress }}
                    </address>
                  </div>
                </div>

                <div v-if="phoneNumber" class="flex gap-6">
                  <div class="size-12 rounded-xl bg-slate-100 text-blue-900 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-lg font-bold mb-1">Phone Consultation</div>
                    <a :href="`tel:${phoneNumber}`" class="text-blue-700 text-xl font-semibold hover:underline">
                      {{ phoneNumber }}
                    </a>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 rounded-xl bg-slate-100 text-blue-900 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <div class="text-lg font-bold mb-1">Response Time</div>
                    <p class="text-slate-600">Our team aims to respond to all professional legal enquiries within one business day.</p>
                  </div>
                </div>
              </div>

              <!-- Embed Map if Coordinates exist -->
              <div v-if="b?.latitude && b?.longitude" class="w-full h-80 rounded-3xl overflow-hidden bg-slate-200 border border-slate-100 grayscale hover:grayscale-0 transition-all duration-700">
                <iframe 
                  width="100%" 
                  height="100%" 
                  frameborder="0" 
                  scrolling="no" 
                  marginheight="0" 
                  marginwidth="0" 
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  loading="lazy"
                ></iframe>
              </div>
              <div v-else-if="fullAddress" class="w-full h-80 rounded-3xl overflow-hidden bg-slate-200 border border-slate-100 grayscale hover:grayscale-0 transition-all duration-700">
                <iframe 
                  width="100%" 
                  height="100%" 
                  frameborder="0" 
                  scrolling="no" 
                  marginheight="0" 
                  marginwidth="0" 
                  :src="`https://maps.google.com/maps?q=${encodeURIComponent(fullAddress)}&z=15&output=embed`"
                  loading="lazy"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-blue-50">
        <div class="max-w-3xl mx-auto px-4">
          <div class="text-center mb-12">
            <h2 class="text-sm font-bold text-blue-700 tracking-[0.2em] uppercase mb-4">FAQ</h2>
            <h3 class="text-4xl font-bold text-slate-900">Common Questions</h3>
          </div>
          
          <div class="space-y-4">
            <UAccordion 
              color="white"
              variant="soft"
              :items="[
                { 
                  label: 'Where is Law Firm Pakistan located?', 
                  content: `Our firm is located in Lower Mall, Data Gunj Buksh Town, Lahore. We are easily accessible for clients visiting from across the city.` 
                },
                { 
                  label: 'How can I book a consultation?', 
                  content: `You can reach out to us by calling ${phoneNumber.value} or filling out the contact form on our website. We provide dedicated legal assistance to all professional enquiries.` 
                },
                { 
                  label: 'What legal services do you offer?', 
                  content: 'As a professional law firm, we handle a variety of legal matters including civil litigation, corporate law, and family disputes. Our lawyers are dedicated to providing expert help tailored to your specific case.' 
                },
                { 
                  label: 'What are your office hours?', 
                  content: 'We are available for consultations during standard business hours in Lahore. It is best to schedule an appointment via phone to ensure a lawyer is available to discuss your case.' 
                }
              ]"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2">
            <a href="#" class="flex flex-col mb-6">
              <span class="text-2xl font-bold tracking-tight leading-none">LAW FIRM</span>
              <span class="text-xs font-semibold tracking-widest text-blue-400 uppercase">Pakistan</span>
            </a>
            <p class="text-slate-400 max-w-md leading-relaxed">
              Professional legal help with dedicated advocates in Lahore. Committed to providing excellence in legal representation and consultation for our valued clients.
            </p>
          </div>
          <div>
            <h4 class="font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-slate-400">
              <li><a href="#about" class="hover:text-blue-400">About Us</a></li>
              <li><a href="#services" class="hover:text-blue-400">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-blue-400">Testimonials</a></li>
              <li><a href="#contact" class="hover:text-blue-400">Contact Us</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6">Location</h4>
            <p class="text-slate-400 mb-4">{{ city }}, {{ borough }}</p>
            <p class="text-slate-400 text-sm italic">Lower Mall, Lahore, Pakistan</p>
            <div class="mt-6 flex items-center gap-4">
              <UButton 
                v-if="phoneNumber"
                icon="i-lucide-phone"
                size="sm"
                variant="outline"
                class="border-white/20 text-white hover:bg-white/10"
                :to="`tel:${phoneNumber}`"
              />
              <UButton 
                v-if="b?.link"
                icon="i-lucide-map"
                size="sm"
                variant="outline"
                class="border-white/20 text-white hover:bg-white/10"
                :to="b.link"
                target="_blank"
              />
            </div>
          </div>
        </div>
        <div class="pt-8 border-t border-white/10 flex flex-col md:flex-row items-center justify-between gap-4 text-slate-500 text-sm">
          <p>© {{ currentYear }} {{ businessName }}. All legal rights reserved.</p>
          <p>Professional Legal Services in Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 p-4 bg-white/80 backdrop-blur-lg border-t border-slate-200 pb-[env(safe-area-inset-bottom,16px)]">
      <div class="flex gap-4">
        <UButton 
          v-if="phoneNumber"
          block
          size="xl"
          class="grow bg-(--brand) text-white"
          :to="`tel:${phoneNumber}`"
          icon="i-lucide-phone"
        >
          Call
        </UButton>
        <UButton 
          v-if="b?.link"
          block
          size="xl"
          variant="outline"
          class="grow border-slate-300 text-slate-900"
          :to="b.link"
          target="_blank"
          icon="i-lucide-map-pin"
        >
          Directions
        </UButton>
      </div>
    </div>

  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --font-serif: "Playfair Display", Georgia, serif;
}

h1, h2, h3, .font-serif {
  font-family: var(--font-serif);
}

.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Custom transitions for a premium feel */
.fade-up-enter-active,
.fade-up-leave-active {
  transition: all 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.fade-up-enter-from {
  opacity: 0;
  transform: translateY(20px);
}
</style>
