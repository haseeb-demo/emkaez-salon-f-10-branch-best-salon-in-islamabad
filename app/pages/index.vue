<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  defineOgImage, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineLocalBusiness,
  useFetch 
} from '#imports'

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source of Truth
const b = computed(() => live.value || ({
  title: "Emkaez Salon | F-10 Branch | Best Salon in Islamabad",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Emporium Mall, markaz F 10/3 F-10, Islamabad, 44000, Pakistan",
  phone: "+92 310 7777959",
  review_count: 425,
  review_rating: 4.8,
  timezone: "Asia/Karachi",
  latitude: 33.6983902,
  longtitude: 73.0115065,
  complete_address: {
    city: "Islamabad",
    borough: "markaz F 10/3 F-10",
    street: "Emporium Mall",
    postal_code: "44000",
    country: "PK"
  },
  open_hours: {
    "Monday": ["11 AM–8:30 PM"],
    "Tuesday": ["11 AM–8:30 PM"],
    "Wednesday": ["11 AM–8:30 PM"],
    "Thursday": ["11 AM–8:30 PM"],
    "Friday": ["11 AM–8:30 PM"],
    "Saturday": ["11 AM–8:30 PM"],
    "Sunday": ["11 AM–8:30 PM"]
  },
  user_reviews: []
} as any))

// Helpers
const clean = (val: unknown): string => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
const isVal = (val: unknown): boolean => !!clean(val) && clean(val).toLowerCase() !== 'n/a'

/**
 * SEO & META
 */
const pageTitle = computed(() => {
  const name = clean(b.value?.title) || 'Emkaez Salon'
  const city = b.value?.complete_address?.city || ''
  return city ? `${name} | ${city}` : name
})

const pageDesc = computed(() => {
  const rating = b.value?.review_rating ? `${b.value.review_rating}/5 rated beauty salon` : 'Beauty salon'
  const loc = b.value?.complete_address?.borough || b.value?.complete_address?.city || ''
  return `Experience premium beauty services at ${clean(b.value?.title)}. ${rating} in ${loc}. Hair styling, manicures, and highly recommended professional care.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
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

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'Emkaez Salon',
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count
  })
])

/**
 * UI STATE
 */
const isMobileMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

/**
 * ACTIONS
 */
const phoneLink = computed(() => b.value?.phone ? `tel:${b.value.phone.replace(/\s+/g, '')}` : null)
const mapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})

const handleContact = () => {
  if (form.value.website) { // Honeypot
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} - Emkaez Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailto = `mailto:${b.value?.emails?.[0] || 'info@emkaez.example'}?subject=${subject}&body=${body}`
  window.location.href = mailto
  formStatus.value = 'success'
}

// Gallery logic - deduplicate and clean
const allImages = computed(() => {
  const imgs = new Set<string>()
  if (b.value?.thumbnail) imgs.add(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) b.value.images.forEach((i: string) => i && imgs.add(i))
  
  // Also include top review images
  if (Array.isArray(b.value?.user_reviews)) {
    b.value.user_reviews.forEach((r: any) => {
      if (Array.isArray(r.Images)) r.Images.forEach((i: string) => i && imgs.add(i))
    })
  }
  return Array.from(imgs).slice(0, 9)
})

const reviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list
    .filter(r => clean(r.Description || r.text_original))
    .slice(0, 6)
})

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-rose-100 [--brand:#be123c] [--brand-dark:#9f1239] [--brand-soft:#fff1f2] [--brand-ink:#881337]">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/80 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 h-16 md:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl md:text-2xl font-bold tracking-tight text-slate-900">
            EMKAEZ<span class="text-(--brand-ink)">SALON</span>
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Gallery', 'Reviews', 'Contact']" :key="item" 
             :href="`#${item.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ item }}
          </a>
          <UButton :to="phoneLink" color="rose" size="lg" class="rounded-full px-6 font-semibold shadow-sm hover:shadow-md transition-all active:scale-95">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMobileMenuOpen = !isMobileMenuOpen" 
                class="md:hidden size-10 flex items-center justify-center rounded-lg hover:bg-slate-50 transition-colors"
                aria-label="Toggle menu"
                :aria-expanded="isMobileMenuOpen">
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 text-slate-600" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0" 
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-b border-slate-100 shadow-xl absolute top-full left-0 w-full p-4 space-y-2">
          <a v-for="item in ['About', 'Services', 'Gallery', 'Reviews', 'Contact']" :key="item"
             :href="`#${item.toLowerCase()}`"
             @click="isMobileMenuOpen = false"
             class="block px-4 py-3 text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) rounded-xl transition-all">
            {{ item }}
          </a>
          <div class="pt-4 border-t border-slate-50">
            <UButton :to="phoneLink" block size="xl" color="rose" class="rounded-xl font-bold">
              Call to Book: {{ b.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8 text-center md:text-left">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-xs md:text-sm font-bold tracking-wide uppercase">
              <span class="relative flex h-2 w-2">
                <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-(--brand) opacity-75"></span>
                <span class="relative inline-flex rounded-full h-2 w-2 bg-(--brand)"></span>
              </span>
              {{ b.category || 'Beauty Salon' }} • {{ b.complete_address?.city || 'Islamabad' }}
            </div>
            
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-slate-900 tracking-tight leading-[1.1] text-balance">
              {{ clean(b.title).split('|')[0] || 'Emkaez Salon' }}
            </h1>
            
            <p class="text-lg md:text-xl text-slate-600 leading-relaxed max-w-xl mx-auto md:mx-0 text-pretty">
              Islamabad's premier destination for luxury hair care and beauty. Experience world-class service in a fully accessible, modern sanctuary.
            </p>

            <div class="flex flex-col sm:flex-row items-center gap-4 justify-center md:justify-start">
              <UButton :to="phoneLink" size="xl" color="rose" class="rounded-2xl px-8 py-4 font-bold text-lg shadow-lg hover:shadow-rose-200 transition-all active:scale-95 group">
                Call to Book
                <template #trailing>
                  <UIcon name="i-lucide-arrow-right" class="size-5 group-hover:translate-x-1 transition-transform" />
                </template>
              </UButton>
              <UButton :to="mapsUrl" size="xl" variant="ghost" color="gray" class="rounded-2xl px-8 py-4 font-semibold text-slate-600 hover:bg-slate-50">
                Get Directions
              </UButton>
            </div>

            <!-- Trust Badges -->
            <div v-if="b.review_rating" class="flex items-center justify-center md:justify-start gap-4 pt-4">
              <div class="flex -space-x-2">
                <div v-for="i in 4" :key="i" class="size-8 rounded-full border-2 border-white bg-slate-100 flex items-center justify-center overflow-hidden">
                  <UIcon name="i-lucide-user" class="size-4 text-slate-400" />
                </div>
              </div>
              <div class="text-left">
                <div class="flex items-center gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         :class="['size-4', i <= Math.floor(b.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-200']" />
                  <span class="ml-1 font-bold text-slate-900">{{ b.review_rating }}</span>
                </div>
                <p class="text-xs text-slate-500 font-medium">From {{ b.review_count }} happy clients</p>
              </div>
            </div>
          </div>

          <div class="relative">
            <div class="aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl bg-slate-100 relative group">
              <img v-if="b.thumbnail" :src="b.thumbnail" 
                   class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
                   alt="Salon Interior" 
                   fetchpriority="high"
                   decoding="async"
                   referrerpolicy="no-referrer" />
              <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-rose-50 to-slate-50">
                <UIcon name="i-lucide-sparkles" class="size-24 text-rose-200" />
              </div>
              <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent"></div>
            </div>
            <!-- Floating Achievement -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-50 max-w-[240px] hidden lg:block animate-bounce-subtle">
              <div class="flex items-start gap-4">
                <div class="size-10 rounded-full bg-rose-100 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-accessibility" class="size-6 text-(--brand-ink)" />
                </div>
                <div>
                  <p class="font-bold text-slate-900 text-sm">Fully Accessible</p>
                  <p class="text-xs text-slate-500 mt-1">Wheelchair-friendly facilities & inclusive service.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section id="about" class="py-16 md:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="stat in [
              { label: 'Rating', value: b.review_rating + '/5', icon: 'i-lucide-star', color: 'text-amber-500' },
              { label: 'Reviews', value: b.review_count + '+', icon: 'i-lucide-message-circle', color: 'text-rose-500' },
              { label: 'Location', value: b.complete_address?.borough?.split(' ')[0] || 'Islamabad', icon: 'i-lucide-map-pin', color: 'text-blue-500' },
              { label: 'Status', value: today && b.open_hours?.[today] ? 'Open Today' : 'Contact Us', icon: 'i-lucide-clock', color: 'text-emerald-500' }
            ]" :key="stat.label" class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 text-center hover:shadow-md transition-shadow">
              <UIcon :name="stat.icon" :class="['size-6 mx-auto mb-3', stat.color]" />
              <p class="text-2xl font-black text-slate-900 tracking-tight">{{ stat.value }}</p>
              <p class="text-sm font-medium text-slate-500 mt-1">{{ stat.label }}</p>
            </div>
          </div>

          <div class="mt-20 grid md:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
              <h2 class="text-3xl md:text-4xl font-black text-slate-900 tracking-tight">Best Beauty Salon in the Heart of Islamabad</h2>
              <div class="space-y-4 text-slate-600 leading-relaxed text-pretty">
                <p>Located in Emporium Mall, Markaz F-10/3, Emkaez Salon is committed to providing a luxurious and inclusive beauty experience. We take pride in our highly skilled team and modern facilities that cater to everyone.</p>
                <p>Our commitment to excellence is reflected in our 4.8-star rating, with clients frequently praising our professional staff and welcoming atmosphere. We offer a full range of premium services, from precision haircuts to professional manicures and pedicures.</p>
              </div>
              <div class="flex flex-wrap gap-3">
                <UBadge v-for="cat in b.categories" :key="cat" color="gray" variant="solid" size="lg" class="rounded-full px-4 py-1">
                  {{ cat }}
                </UBadge>
                <UBadge color="gray" variant="solid" size="lg" class="rounded-full px-4 py-1">Wheelchair Accessible</UBadge>
                <UBadge color="gray" variant="solid" size="lg" class="rounded-full px-4 py-1">Professional Staff</UBadge>
              </div>
            </div>
            <div class="bg-(--brand-soft) rounded-3xl p-8 md:p-12 relative overflow-hidden">
              <div class="absolute top-0 right-0 p-8">
                <UIcon name="i-lucide-quote" class="size-16 text-rose-100" />
              </div>
              <p class="relative z-10 text-xl font-medium text-(--brand-ink) italic leading-relaxed">
                "I’m a wheelchair user and I was searching for accessible salons... I am very pleased with the haircut by Marie... salon was fully accessible for wheelchair. I wish we get more salons like this."
              </p>
              <p class="mt-6 font-bold text-slate-900">— Shafaq Abbasi, Client</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl md:text-5xl font-black text-slate-900 tracking-tight">Our Premium Services</h2>
            <p class="text-slate-500 font-medium">Expert care tailored to your unique beauty needs.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in [
              { title: 'Hair Styling & Cutting', desc: 'Precision cuts, amazing layers, and professional blow-dries by stylists like Marie, Neha, and Ashir.', icon: 'i-lucide-scissors' },
              { title: 'Nail Care', desc: 'Expert manicure and pedicure services focused on both aesthetics and health, as recommended by our regulars.', icon: 'i-lucide-sparkle' },
              { title: 'Professional Styling', desc: 'Complete hair styling and finishing for any occasion, ensuring you leave looking and feeling your best.', icon: 'i-lucide-star' }
            ]" :key="service.title" class="group p-8 rounded-3xl border border-slate-100 bg-white hover:border-(--brand) transition-all hover:shadow-xl hover:-translate-y-1">
              <div class="size-14 rounded-2xl bg-slate-50 flex items-center justify-center mb-6 group-hover:bg-(--brand-soft) transition-colors">
                <UIcon :name="service.icon" class="size-7 text-slate-400 group-hover:text-(--brand-ink) transition-colors" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-500 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div class="mt-16 bg-slate-900 rounded-3xl p-8 md:p-16 flex flex-col md:flex-row items-center justify-between gap-8 text-center md:text-left">
            <div class="space-y-4">
              <h3 class="text-2xl md:text-3xl font-bold text-white">Ready for a transformation?</h3>
              <p class="text-slate-400">Our professional staff is ready to help you achieve your perfect look.</p>
            </div>
            <UButton :to="phoneLink" size="xl" color="rose" class="rounded-2xl px-10 py-5 font-black text-lg">
              Book Your Appointment
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="allImages.length >= 3" id="gallery" class="py-20 md:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="space-y-4">
              <h2 class="text-3xl md:text-5xl font-black text-slate-900 tracking-tight">Our Work</h2>
              <p class="text-slate-500 font-medium">See the results our professional stylists achieve every day.</p>
            </div>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in allImages" :key="img" 
                 class="aspect-square rounded-2xl md:rounded-3xl overflow-hidden bg-slate-200 group"
                 :class="idx === 0 ? 'col-span-2 row-span-2 aspect-auto' : ''">
              <img :src="img" 
                   class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" 
                   alt="Salon service"
                   loading="lazy"
                   referrerpolicy="no-referrer" />
            </div>
          </div>
          <p class="text-center mt-8 text-sm text-slate-400">Selected salon and customer submitted photos.</p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl md:text-5xl font-black text-slate-900 tracking-tight">Selected Reviews</h2>
            <div class="flex items-center justify-center gap-2">
              <div class="flex">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 text-amber-400 fill-amber-400" />
              </div>
              <span class="font-bold text-xl">{{ b.review_rating }} Rating</span>
            </div>
            <p class="text-slate-500 font-medium">Join over {{ b.review_count }} happy clients who trust us.</p>
          </div>

          <div v-if="reviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in reviews" :key="rev.review_id" class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="lg" class="bg-rose-50 text-(--brand-ink) font-bold" />
                <div>
                  <p class="font-bold text-slate-900 leading-none">{{ rev.Name || 'Verified Client' }}</p>
                  <div class="flex gap-0.5 mt-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                           :class="['size-3', i <= rev.Rating ? 'text-amber-400 fill-amber-400' : 'text-slate-200']" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 leading-relaxed italic line-clamp-6">"{{ rev.Description || rev.text_original }}"</p>
              <p v-if="rev.When" class="mt-auto pt-6 text-xs font-bold text-slate-400 uppercase tracking-widest">{{ rev.When }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section id="location" class="py-20 md:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16">
          
          <div class="space-y-12">
            <div class="space-y-6">
              <h2 class="text-3xl md:text-4xl font-black text-slate-900 tracking-tight">Visit Us</h2>
              <div class="space-y-4">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center shrink-0 border border-slate-100">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-rose-500" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Address</p>
                    <p class="text-slate-600 mt-1">{{ b.address }}</p>
                    <UButton :to="mapsUrl" variant="link" color="rose" class="px-0 mt-2 font-bold">
                      Get Directions
                    </UButton>
                  </div>
                </div>
                <div v-if="b.phone" class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center shrink-0 border border-slate-100">
                    <UIcon name="i-lucide-phone" class="size-6 text-rose-500" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Phone</p>
                    <p class="text-slate-600 mt-1">{{ b.phone }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="space-y-6">
              <h3 class="text-2xl font-bold text-slate-900">Opening Hours</h3>
              <div class="bg-white rounded-3xl border border-slate-100 divide-y divide-slate-50 overflow-hidden shadow-sm">
                <div v-for="(hours, day) in b.open_hours" :key="day" 
                     class="flex justify-between items-center px-6 py-4"
                     :class="today === day ? 'bg-(--brand-soft) text-(--brand-ink)' : 'text-slate-600'">
                  <span class="font-bold">{{ day }}</span>
                  <span class="font-medium">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                </div>
              </div>
            </div>
          </div>

          <div class="relative h-[400px] lg:h-full min-h-[400px] rounded-3xl overflow-hidden shadow-xl border-4 border-white bg-slate-200">
            <iframe 
              v-if="b.latitude && (b.longtitude || b.longitude)"
              width="100%" 
              height="100%" 
              style="border:0" 
              loading="lazy" 
              allowfullscreen
              referrerpolicy="no-referrer-when-downgrade"
              :src="`https://www.google.com/maps/embed/v1/place?key=NOT_REQUIRED_FOR_EMBED_NO_API_KEY&q=${b.latitude},${b.longtitude || b.longitude}`">
            </iframe>
            <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center space-y-4">
              <UIcon name="i-lucide-map" class="size-16 text-slate-300" />
              <p class="font-bold text-slate-500">View location on Google Maps</p>
              <UButton :to="mapsUrl" color="rose" class="rounded-xl px-6">Open External Map</UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16">
          <div class="space-y-8">
            <h2 class="text-3xl md:text-5xl font-black text-slate-900 tracking-tight">Get in Touch</h2>
            <p class="text-lg text-slate-600 leading-relaxed text-pretty">
              Have a question or want to book a special appointment? Send us a message and our team will get back to you.
            </p>
            
            <div class="space-y-6">
              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 flex items-center gap-4">
                <div class="size-12 rounded-xl bg-white flex items-center justify-center shrink-0 shadow-xs">
                  <UIcon name="i-lucide-help-circle" class="size-6 text-rose-500" />
                </div>
                <div>
                  <p class="font-bold text-slate-900">Professional Advice</p>
                  <p class="text-sm text-slate-500">Unsure about a service? Our experts are here to help.</p>
                </div>
              </div>
            </div>
          </div>

          <div class="bg-white p-8 md:p-10 rounded-3xl border border-slate-100 shadow-xl">
            <form v-if="formStatus !== 'success'" @submit.prevent="handleContact" class="space-y-6">
              <!-- Honeypot -->
              <input v-model="form.website" type="text" name="website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />
              
              <div class="grid md:grid-cols-2 gap-6">
                <div class="space-y-2">
                  <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                  <input id="name" v-model="form.name" required maxlength="100" type="text" autocomplete="name" 
                         class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-slate-50 focus:bg-white" />
                </div>
                <div class="space-y-2">
                  <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                  <input id="email" v-model="form.email" required maxlength="254" type="email" autocomplete="email" 
                         class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-slate-50 focus:bg-white" />
                </div>
              </div>
              <div class="space-y-2">
                <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                <input id="phone" v-model="form.phone" maxlength="30" type="tel" autocomplete="tel" 
                       class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-slate-50 focus:bg-white" />
              </div>
              <div class="space-y-2">
                <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                <textarea id="message" v-model="form.message" required maxlength="2000" rows="4" 
                          class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all bg-slate-50 focus:bg-white"></textarea>
              </div>

              <div class="pt-4">
                <p class="text-xs text-slate-400 mb-4 italic">This form prepares an email message in your default application.</p>
                <UButton type="submit" block size="xl" color="rose" class="rounded-xl font-bold py-4">
                  Send Message
                </UButton>
              </div>
            </form>

            <div v-else class="text-center py-12 space-y-6">
              <div class="size-20 bg-emerald-100 rounded-full flex items-center justify-center mx-auto">
                <UIcon name="i-lucide-check" class="size-10 text-emerald-600" />
              </div>
              <div class="space-y-2">
                <h3 class="text-2xl font-bold text-slate-900">Ready to Send!</h3>
                <p class="text-slate-600">Your email application should have opened. If not, please contact us directly at:</p>
                <p class="font-black text-xl text-(--brand-ink)">{{ b.phone }}</p>
              </div>
              <UButton @click="formStatus = 'idle'" variant="ghost" color="rose" class="font-bold">Send another message</UButton>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-12 md:pb-20">
      <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 lg:grid-cols-4 gap-12 border-b border-slate-800 pb-16">
        <div class="space-y-6">
          <span class="text-2xl font-black tracking-tight">EMKAEZ<span class="text-rose-500">SALON</span></span>
          <p class="text-slate-400 text-sm leading-relaxed">
            Islamabad's premium beauty salon in Emporium Mall. Specialized in luxury hair care, styling, and professional beauty services.
          </p>
          <div v-if="b.review_rating" class="flex items-center gap-2">
            <UIcon name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
            <span class="font-bold text-sm">{{ b.review_rating }} Rating</span>
            <span class="text-slate-500 text-sm">({{ b.review_count }} reviews)</span>
          </div>
        </div>
        
        <div class="space-y-6">
          <h4 class="font-bold text-lg uppercase tracking-widest text-rose-500">Quick Links</h4>
          <ul class="space-y-4">
            <li v-for="item in ['About', 'Services', 'Gallery', 'Reviews', 'Contact']" :key="item">
              <a :href="`#${item.toLowerCase()}`" class="text-slate-400 hover:text-white transition-colors">{{ item }}</a>
            </li>
          </ul>
        </div>

        <div class="space-y-6">
          <h4 class="font-bold text-lg uppercase tracking-widest text-rose-500">Visit Us</h4>
          <p class="text-slate-400 text-sm">{{ b.address }}</p>
          <div class="flex flex-col gap-2">
            <a :href="phoneLink" class="text-white font-bold hover:text-rose-400 transition-colors">{{ b.phone }}</a>
            <p v-if="today && b.open_hours?.[today]" class="text-slate-400 text-sm">Open Today: {{ b.open_hours[today][0] }}</p>
          </div>
        </div>

        <div class="space-y-6">
          <h4 class="font-bold text-lg uppercase tracking-widest text-rose-500">Location</h4>
          <div class="rounded-2xl overflow-hidden h-40 bg-slate-800 grayscale">
            <iframe 
              v-if="b.latitude && (b.longtitude || b.longitude)"
              width="100%" height="100%" style="border:0" loading="lazy" 
              :src="`https://www.google.com/maps/embed/v1/place?key=NOT_REQUIRED&q=${b.latitude},${b.longtitude || b.longitude}`">
            </iframe>
          </div>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 mt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-500 text-xs font-bold uppercase tracking-widest">
        <p>© {{ new Date().getFullYear() }} {{ clean(b.title).split('|')[0] }}. All rights reserved.</p>
        <p>Referrer Policy: no-referrer</p>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] pointer-events-none">
      <div class="max-w-md mx-auto grid grid-cols-2 gap-3 pointer-events-auto">
        <UButton :to="phoneLink" size="xl" color="rose" class="rounded-2xl font-bold shadow-2xl py-4 h-14">
          <template #leading>
            <UIcon name="i-lucide-phone" class="size-5" />
          </template>
          Call
        </UButton>
        <UButton :to="mapsUrl" size="xl" variant="solid" color="gray" class="rounded-2xl font-bold shadow-2xl py-4 h-14 bg-white text-slate-900 hover:bg-slate-50">
          <template #leading>
            <UIcon name="i-lucide-map-pin" class="size-5" />
          </template>
          Directions
        </UButton>
      </div>
    </div>

  </div>
</template>

<style>
@keyframes bounce-subtle {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
.animate-bounce-subtle {
  animation: bounce-subtle 4s ease-in-out infinite;
}
</style>
