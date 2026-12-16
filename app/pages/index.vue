<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// OG Meta
useSeoMeta({
  title: `${b.value?.title || 'Law Firm'} | Legal Services in ${b.value?.complete_address?.city || 'Lahore'}`,
  description: `Professional legal services provided by ${b.value?.title || 'our firm'} in ${b.value?.complete_address?.city || 'Lahore'}. Dedicated to providing expert legal guidance and support.`,
  ogTitle: `${b.value?.title || 'Law Firm'} | Legal Services`,
  ogDescription: `Professional legal services provided by ${b.value?.title || 'our firm'} in ${b.value?.complete_address?.city || 'Lahore'}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Law Firm'}`,
  twitterDescription: `Professional legal services provided by ${b.value?.title || 'our firm'} in ${b.value?.complete_address?.city || 'Lahore'}.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const businessName = computed(() => cleanString(b.value?.title) || 'Law Firm')
const city = computed(() => b.value?.complete_address?.city || 'Lahore')
const phone = computed(() => cleanString(b.value?.phone))

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

const reviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => cleanString(r.Description))
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 selection:bg-blue-100" style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <a href="#main-content" class="sr-only">Skip to content</a>

    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="text-2xl font-bold text-gray-900 tracking-tight">{{ businessName }}</div>
        
        <div class="hidden md:flex gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
        </div>
        
        <UButton :to="`tel:${phone}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-2 rounded-md">Call Now</UButton>
        
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-expanded="isMobileMenuOpen" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden border-t p-4 flex flex-col gap-4 bg-white">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMobileMenuOpen = false" class="text-lg font-medium">{{ link.name }}</a>
      </div>
    </header>

    <main id="main-content" class="scroll-smooth">
      <section class="relative py-20 bg-(--brand-soft)">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-5xl md:text-6xl font-bold tracking-tight text-gray-900 mb-6">{{ businessName }}</h1>
            <p class="text-xl text-gray-600 mb-8 leading-relaxed">Dedicated professional legal help in {{ city }}. We provide expert guidance with integrity, precision, and a commitment to your legal success.</p>
            <div class="flex gap-4">
              <UButton href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-md font-semibold">Get Legal Counsel</UButton>
              <UButton :to="`tel:${phone}`" variant="ghost" class="border border-gray-300 px-8 py-3 rounded-md text-gray-700">Call Us</UButton>
            </div>
          </div>
          <div class="h-80 bg-gray-200 rounded-2xl flex items-center justify-center overflow-hidden">
            <img :src="b?.thumbnail || 'https://images.unsplash.com/photo-1589829545856-d11e5138139d?auto=format&fit=crop&q=80&w=800'" alt="Professional legal setting" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <section id="about" class="py-20 mx-auto max-w-3xl px-4">
        <h2 class="text-3xl font-bold mb-8">About Our Practice</h2>
        <p class="text-lg text-gray-600 mb-6 leading-relaxed">At {{ businessName }}, we understand that legal challenges require professional attention and focused dedication. Based in {{ city }}, our firm is built on a foundation of trust, providing clients with the clarity and legal support they need to navigate complex situations effectively.</p>
        <p class="text-lg text-gray-600 leading-relaxed">Our team of experienced lawyers is committed to offering personalized legal advice. Whether you are dealing with personal legal matters or business-related issues, we focus on delivering professional solutions tailored to your unique requirements.</p>
      </section>

      <section id="services" class="py-20 bg-gray-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12 text-center">Our Legal Areas</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-gavel" class="size-10 text-(--brand) mb-6" />
              <h3 class="text-xl font-semibold mb-4">Litigation Support</h3>
              <p class="text-gray-600">Expert representation and strategic advice to protect your interests through legal processes.</p>
            </div>
            <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-file-text" class="size-10 text-(--brand) mb-6" />
              <h3 class="text-xl font-semibold mb-4">Legal Documentation</h3>
              <p class="text-gray-600">Meticulous preparation and review of legal documents to ensure full compliance and protection.</p>
            </div>
            <div class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
              <UIcon name="i-lucide-users" class="size-10 text-(--brand) mb-6" />
              <h3 class="text-xl font-semibold mb-4">Legal Consultancy</h3>
              <p class="text-gray-600">Personalized consultations to discuss your situation and outline the best path forward.</p>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 px-4">
        <div class="mx-auto max-w-5xl">
          <h2 class="text-3xl font-bold mb-12 text-center">Client Experiences</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in reviews.slice(0, 4)" :key="review.review_id" class="p-6 border border-gray-100 rounded-lg bg-white shadow-sm">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-semibold">{{ review.Name }}</div>
                  <div class="text-sm text-gray-500">{{ review.When }}</div>
                </div>
              </div>
              <p class="text-gray-700 italic">"{{ review.text_original }}"</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-gray-900 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Let's Discuss Your Legal Needs</h2>
            <p class="text-gray-400 mb-8">Whether you need advice or representation, we are here to assist. Fill out the form, and your email client will open to send us your request directly.</p>
            <div class="flex flex-col gap-4">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-(--brand-soft)" />
                <span>{{ phone }}</span>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-soft)" />
                <span>{{ b?.complete_address?.street }}, {{ city }}</span>
              </div>
            </div>
          </div>
          
          <form @submit.prevent class="bg-white p-8 rounded-xl text-gray-900">
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Name</label>
              <input type="text" required class="w-full p-3 border rounded-md" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Email</label>
              <input type="email" required class="w-full p-3 border rounded-md" />
            </div>
            <div class="mb-6">
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea required rows="4" class="w-full p-3 border rounded-md"></textarea>
            </div>
            <button type="submit" class="w-full bg-(--brand) text-white font-bold py-3 rounded-md">Send Message</button>
            <p class="text-xs text-gray-500 mt-4 italic">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 bg-gray-50 border-t border-gray-100 text-center text-sm text-gray-600">
      <p class="mb-2">{{ businessName }} | Professional Legal Services in {{ city }}</p>
      <p>&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-gray-100 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${phone}`" class="flex-1 bg-(--brand) text-white justify-center py-3 rounded-md">Call</UButton>
      <UButton href="#contact" class="flex-1 border border-gray-300 justify-center py-3 rounded-md">Message</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
