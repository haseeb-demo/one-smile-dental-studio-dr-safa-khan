<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | ${b.value?.category || 'Dental Care'} in Karachi`,
  description: b.value?.description || `Professional dental care at ${b.value?.title || 'One Smile Dental Studio'}. Serving the community in Karachi with comprehensive dental services.`
})

// Mandatory OG Images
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

const isMobileMenuOpen = ref(false)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })

function cleanString(val: unknown) {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

function handleContactSubmit() {
  if (form.value.website) return // Honeypot
  if (!form.value.name || !form.value.email || !form.value.message) return

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone || 'N/A'}\n\nMessage:\n${form.value.message}`
  )
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@dentalstudio.com'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 p-4 bg-(--brand) text-white">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <div class="font-bold text-xl text-(--brand-ink)">{{ b?.title || 'Dental Studio' }}</div>
        
        <div class="hidden md:flex gap-6">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
        </div>

        <UButton :to="`tel:${b?.phone}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <div v-if="isMobileMenuOpen" class="md:hidden border-t bg-white p-4 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMobileMenuOpen = false" class="text-lg">{{ link.name }}</a>
      </div>
    </header>

    <main id="main">
      <section class="py-20 px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-bold mb-6 text-pretty">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Providing professional dental care and oral health solutions in Karachi.</p>
        <div class="flex gap-4 justify-center">
          <UButton :to="`tel:${b?.phone}`" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Call {{ b?.phone }}</UButton>
        </div>
      </section>

      <section id="about" class="py-20 px-4 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-8 text-(--brand-ink)">About Our Studio</h2>
          <p class="text-lg leading-relaxed text-gray-700">One Smile Dental Studio, led by Dr. Safa Khan, offers high-quality dental services in Phase 7, DHA Karachi. We are committed to providing personalized care in a professional environment.</p>
        </div>
      </section>

      <section id="services" class="py-20 px-4">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-12">Our Services</h2>
          <div class="grid md:grid-cols-2 gap-6">
            <div v-for="cat in b?.categories" :key="cat" class="p-6 border rounded-xl bg-white shadow-xs">
              <h3 class="text-xl font-semibold">{{ cat }}</h3>
            </div>
          </div>
        </div>
      </section>

      <section id="location" class="py-20 px-4 bg-gray-50">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-8">Visit Us</h2>
          <div class="grid md:grid-cols-2 gap-12">
            <div>
              <p class="text-lg mb-2">{{ b?.complete_address?.street }}</p>
              <p class="text-lg">{{ b?.complete_address?.borough }}, {{ b?.complete_address?.city }}</p>
              <a :href="`tel:${b?.phone}`" class="block mt-4 text-(--brand) font-semibold">{{ b?.phone }}</a>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4">
        <div class="max-w-2xl mx-auto">
          <h2 class="text-3xl font-bold mb-8">Get in Touch</h2>
          <form @submit.prevent="handleContactSubmit" class="flex flex-col gap-4">
            <input type="text" v-model="form.website" tabindex="-1" class="hidden" aria-hidden="true" autocomplete="off" />
            <label class="block">
              <span class="text-sm font-medium">Name</span>
              <input v-model="form.name" required class="w-full mt-1 p-3 border rounded-md" />
            </label>
            <label class="block">
              <span class="text-sm font-medium">Email</span>
              <input v-model="form.email" type="email" required class="w-full mt-1 p-3 border rounded-md" />
            </label>
            <label class="block">
              <span class="text-sm font-medium">Message</span>
              <textarea v-model="form.message" required rows="4" class="w-full mt-1 p-3 border rounded-md"></textarea>
            </label>
            <button type="submit" class="bg-(--brand) text-white p-3 rounded-md hover:bg-(--brand-dark)">Submit Enquiry</button>
            <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
            <p v-if="formStatus === 'success'" class="text-sm text-green-700 bg-green-50 p-3 rounded">Your email app should have opened. If it did not, contact us directly at {{ b?.emails?.[0] || 'info@dentalstudio.com' }}.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 px-4 border-t text-center text-sm text-gray-600">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand)">Call</UButton>
      <UButton :to="b?.link" target="_blank" class="flex-1 bg-(--brand-soft) text-(--brand-ink)">Directions</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
