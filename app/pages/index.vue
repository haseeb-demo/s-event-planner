<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 73.0978099,
  input_id: '82480ef5-9c67-46be-9624-517f0bd3174f',
  link: 'https://www.google.com/maps/place/S+Event+Planner/data=!4m7!3m6!1s0x24340afe72f2be5:0xd9788ee22d59d1dd!8m2!3d33.6369909!4d73.0978099!16s%2Fg%2F11sw4brztd!19sChIJ5Ssv569AQwIR3dFZLeKOeNk?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  cid: '15670432005510255069',
  title: 'S Event Planner',
  categories: ['Event planner'],
  category: 'Event planner',
  address: 'H no 61, S Event Planner, 43/13 St 2, Bilal Colony Shamsabad, Rawalpindi, 46000, Pakistan',
  open_hours: {
    Friday: ['9:30 AM–10:30 PM'],
    Monday: ['9:30 AM–10:30 PM'],
    Saturday: ['9:30 AM–10:30 PM'],
    Sunday: ['9:30 AM–10:30 PM'],
    Thursday: ['9:30 AM–10:30 PM'],
    Tuesday: ['9:30 AM–10:30 PM'],
    Wednesday: ['9:30 AM–10:30 PM']
  },
  popular_times: {},
  web_site: '',
  phone: '+92 349 8949836',
  plus_code: 'J3PX+Q4 Rawalpindi, Pakistan',
  review_count: 22,
  review_rating: 5,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 1, '5': 21 },
  latitude: 33.6369909,
  longtitude: 73.0978099,
  status: '',
  description: '',
  reviews_link: '',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfaXqN83roFUfVOXo-SAPSQ9Uql-hVg0nR1SIlR41ZbQWot8X8B9TQFADzwnMmZmlRQNa2UouCxOl1f_fizVhw78Nhh3tcT-kKsJhnghzNBLUWQchvZQCkOC_UdnKP2wpPJHeRiPw=w408-h408-k-no',
  timezone: 'Asia/Karachi',
  price_range: '',
  data_id: '0x24340afe72f2be5:0xd9788ee22d59d1dd',
  street_view_url: '',
  place_id: 'ChIJ5Ssv569AQwIR3dFZLeKOeNk',
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: '', source: '' },
  owner: { id: '113172461776917907175', name: 'S Event Planner (Owner)', link: 'https://www.google.com/maps/contrib/113172461776917907175' },
  complete_address: { borough: 'Bilal Colony Shamsabad', street: 'H no 61, 43/13 St 2', city: 'Rawalpindi', postal_code: '46000', state: '', country: 'PK' },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [],
  user_reviews_extended: null,
  emails: null
})

const title = computed(() => {
  const t = cleanString(b.value?.title) || 'S Event Planner'
  const c = cleanString(b.value?.complete_address?.city) || cleanString(b.value?.complete_address?.borough) || 'Rawalpindi'
  const cat = cleanString(b.value?.category) || 'Event Planner'
  return `${t} | ${cat} in ${c}`
})

const description = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc
  const cat = cleanString(b.value?.category) || 'Event Planning Services'
  const city = cleanString(b.value?.complete_address?.city) || 'Rawalpindi'
  return `Professional ${cat.toLowerCase()} in ${city}. Specializing in bespoke event styling, floral arrangements, balloons, and complete coordination for weddings and celebrations.`
})

useSeoMeta({
  title: title,
  description: description,
  ogTitle: title,
  ogDescription: description,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title,
  twitterDescription: description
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

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'S Event Planner')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Event Planner')
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessEmail = computed(() => {
  const emails = safeArray<string>(b.value?.emails)
  for (const e of emails) {
    const cleaned = cleanString(e)
    if (cleaned) return cleaned
  }
  return ''
})
const businessWebsite = computed(() => cleanString(b.value?.web_site))
const businessThumbnail = computed(() => cleanString(b.value?.thumbnail))

const formattedAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return cleanString(b.value?.address)
  const parts = [
    cleanString(addr.street),
    cleanString(addr.borough),
    cleanString(addr.city),
    cleanString(addr.postal_code),
    cleanString(addr.country)
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : cleanString(b.value?.address)
})

const mapQuery = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude ?? b.value?.longtitude
  if (lat && lon) return `${lat},${lon}`
  return encodeURIComponent(formattedAddress.value || businessTitle.value)
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude ?? b.value?.longtitude
  if (lat && lon) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = formattedAddress.value
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const externalMapUrl = computed(() => {
  return cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${mapQuery.value}`
})

const allImages = computed(() => {
  const imgs = new Set<string>()
  const thumb = businessThumbnail.value
  if (thumb) imgs.add(thumb)
  for (const img of safeArray<string>(b.value?.images)) {
    const c = cleanString(img)
    if (c) imgs.add(c)
  }
  for (const rev of safeArray<any>(b.value?.user_reviews)) {
    for (const rImg of safeArray<string>(rev?.Images)) {
      const c = cleanString(rImg)
      if (c) imgs.add(c)
    }
  }
  return Array.from(imgs)
})

const allReviews = computed(() => {
  const reviews = safeArray<any>(b.value?.user_reviews)
  const extended = safeArray<any>(b.value?.user_reviews_extended)
  const map = new Map<string, any>()
  for (const r of [...reviews, ...extended]) {
    const id = cleanString(r?.review_id) || cleanString(r?.Name) + cleanString(r?.When)
    if (id && !map.has(id)) {
      const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
      if (text) {
        map.set(id, {
          id,
          name: cleanString(r?.Name) || 'Verified Client',
          profilePicture: cleanString(r?.ProfilePicture),
          rating: Number(r?.Rating) || 5,
          text,
          when: cleanString(r?.published_at) ? new Date(r.published_at).toLocaleDateString(undefined, { year: 'numeric', month: 'short', day: 'numeric' }) : cleanString(r?.When),
          images: safeArray<string>(r?.Images).map(x => cleanString(x)).filter(Boolean),
          ownerReply: cleanString(r?.reply_text_original)
        })
      }
    }
  }
  return Array.from(map.values()).slice(0, 6)
})

const openHoursMap = computed(() => {
  const hours = b.value?.open_hours
  if (!hours || typeof hours !== 'object') return null
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const result: { day: string; times: string[]; isToday: boolean }[] = []
  for (const day of days) {
    const val = (hours as any)[day]
    const times = Array.isArray(val) ? val.map(x => cleanString(x)).filter(Boolean) : (val ? [cleanString(String(val))] : ['Closed'])
    result.push({ day, times: times.length ? times : ['Closed'], isToday: false })
  }
  return result
})

const todayDayName = ref('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIndex = new Date().getDay()
    todayDayName.value = days[todayIndex]
  } catch (e) {
    todayDayName.value = ''
  }
})

const activeHours = computed(() => {
  if (!openHoursMap.value) return null
  return openHoursMap.value.map(item => ({
    ...item,
    isToday: item.day === todayDayName.value
  }))
})

const mobileMenuOpen = ref(false)

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your email app should have opened. If it did not, contact us directly.'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const phone = cleanString(contactForm.value.phone)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields (Name, Email, Message).'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formMessage.value = 'Input exceeds maximum allowed length.'
    return
  }

  const recipient = businessEmail.value || 'info@s-eventplanner.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened with your message ready to send. If it did not, contact us directly at ${recipient}.`
  } catch (e) {
    formStatus.value = 'error'
    formMessage.value = `Unable to open email application. Please contact us directly at ${recipient}.`
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-rose-100 selection:text-rose-900 [--brand:#e11d48] [--brand-dark:#be123c] [--brand-soft:#fff1f2] [--brand-ink:#9f1239]">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="flex items-center gap-3 group">
          <div v-if="businessThumbnail" class="size-10 rounded-xl overflow-hidden bg-zinc-100 border border-zinc-200 shrink-0">
            <img :src="businessThumbnail" :alt="businessTitle" referrerpolicy="no-referrer" width="40" height="40" class="w-full h-full object-cover" @error="($event.target as HTMLElement).style.display = 'none'" />
          </div>
          <div class="flex flex-col">
            <span class="font-serif text-xl tracking-tight font-semibold text-zinc-900 group-hover:text-(--brand) transition-colors">{{ businessTitle }}</span>
            <span class="text-xs text-zinc-500 font-medium tracking-wide uppercase">{{ businessCategory }}</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Offerings</a>
          <a href="#gallery" class="hover:text-zinc-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-medium text-zinc-700 bg-zinc-50 border border-zinc-200 px-4 py-2.5 rounded-full hover:bg-zinc-100 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 text-sm font-medium text-white bg-(--brand) px-5 py-2.5 rounded-full hover:bg-(--brand-dark) transition-colors shadow-xs">
            <span>Enquire Now</span>
            <UIcon name="i-lucide-arrow-right" class="size-4" />
          </a>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2.5 text-zinc-700 hover:text-zinc-900 focus:outline-hidden"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-6 py-6 space-y-4">
        <nav class="flex flex-col space-y-3 text-base font-medium text-zinc-700">
          <a href="#about" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">About</a>
          <a href="#services" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">Offerings</a>
          <a href="#gallery" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">Gallery</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">Reviews</a>
          <a href="#hours" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">Hours</a>
          <a href="#contact" @click="mobileMenuOpen = false" class="hover:text-(--brand) py-1">Contact</a>
        </nav>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 text-sm font-medium text-zinc-800 bg-zinc-50 border border-zinc-200 px-4 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" @click="mobileMenuOpen = false" class="flex items-center justify-center gap-2 text-sm font-medium text-white bg-(--brand) px-5 py-3 rounded-xl">
            <span>Enquire Now</span>
            <UIcon name="i-lucide-arrow-right" class="size-4" />
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section id="top" class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-radial from-(--brand-soft)/50 via-white to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>Professional {{ businessCategory }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold tracking-tight text-zinc-900 text-balance">
                Elevating your celebrations with exceptional design & styling
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 font-normal leading-relaxed text-pretty max-w-2xl mx-auto lg:mx-0">
                Crafting unforgettable moments through bespoke decor, floral artistry, atmospheric lighting, and meticulous event coordination tailored to your vision.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 text-base font-medium text-white bg-(--brand) px-8 py-4 rounded-full hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <span>Start Planning Your Event</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
                <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 text-base font-medium text-zinc-800 bg-white border border-zinc-300 px-8 py-4 rounded-full hover:bg-zinc-50 transition-colors">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call {{ businessPhone }}</span>
                </a>
              </div>

              <div class="pt-6 border-t border-zinc-200/80 flex flex-wrap items-center justify-center lg:justify-start gap-6 text-sm text-zinc-600">
                <div v-if="b?.review_rating" class="flex items-center gap-2">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="font-semibold text-zinc-900">{{ b.review_rating }} / 5.0</span>
                  <span v-if="b?.review_count" class="text-zinc-400">({{ b.review_count }} verified reviews)</span>
                </div>
                <div v-if="formattedAddress" class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ formattedAddress }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 rounded-3xl bg-(--brand-soft) blur-2xl opacity-70 -z-10"></div>
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-zinc-100 border border-zinc-200">
                  <img 
                    v-if="allImages[0]" 
                    :src="allImages[0]" 
                    :alt="businessTitle" 
                    referrerpolicy="no-referrer"
                    width="600"
                    height="750"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center text-zinc-400 bg-zinc-50">
                    <UIcon name="i-lucide-calendar-heart" class="size-16 mb-4 text-(--brand)" />
                    <span class="font-serif text-lg text-zinc-700">{{ businessTitle }}</span>
                    <span class="text-xs mt-1">Professional Event Planning & Decor</span>
                  </div>
                </div>

                <div v-if="allImages[1]" class="absolute -bottom-6 -left-6 w-36 h-36 rounded-2xl overflow-hidden shadow-xl border-4 border-white hidden sm:block bg-zinc-100">
                  <img :src="allImages[1]" alt="Event detail" referrerpolicy="no-referrer" width="144" height="144" class="w-full h-full object-cover" loading="lazy" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-zinc-200 bg-zinc-50/50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 bg-white rounded-2xl border border-zinc-200/60 shadow-xs">
              <div class="text-3xl font-serif font-bold text-zinc-900 mb-1">
                {{ b?.review_rating ? `${b.review_rating}.0` : '5.0' }}
              </div>
              <div class="text-xs uppercase tracking-wider text-zinc-500 font-medium">Customer Rating</div>
            </div>
            <div class="p-4 bg-white rounded-2xl border border-zinc-200/60 shadow-xs">
              <div class="text-3xl font-serif font-bold text-zinc-900 mb-1">
                {{ b?.review_count ? `${b.review_count}+` : '20+' }}
              </div>
              <div class="text-xs uppercase tracking-wider text-zinc-500 font-medium">Successful Events</div>
            </div>
            <div class="p-4 bg-white rounded-2xl border border-zinc-200/60 shadow-xs">
              <div class="text-3xl font-serif font-bold text-zinc-900 mb-1">100%</div>
              <div class="text-xs uppercase tracking-wider text-zinc-500 font-medium">Dedication</div>
            </div>
            <div class="p-4 bg-white rounded-2xl border border-zinc-200/60 shadow-xs">
              <div class="text-3xl font-serif font-bold text-zinc-900 mb-1">Custom</div>
              <div class="text-xs uppercase tracking-wider text-zinc-500 font-medium">Design Packages</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-info" class="size-3.5" />
                <span>About Our Approach</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
                Transforming your special occasions into lifelong memories
              </h2>
              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
                {{ cleanString(b?.description) || `At ${businessTitle}, we pride ourselves on exceptional attention to detail, personalized styling, and reliable coordination. Whether it's an intimate bridal shower, a vibrant mehndi celebration, or a milestone birthday, our team brings your creative vision to life with professional expertise and passion.` }}
              </p>
              
              <div class="space-y-4 pt-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-sparkles" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Bespoke Decor & Styling</h3>
                    <p class="text-sm text-zinc-600 mt-1">Curated balloon installations, elegant floral arrangements, and atmospheric LED lighting designed specifically for your theme.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Punctual & Reliable Execution</h3>
                    <p class="text-sm text-zinc-600 mt-1">Reviewers consistently praise our prompt communication, strict adherence to schedules, and calm professionalism under tight deadlines.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-heart-handshake" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Client-Centered Experience</h3>
                    <p class="text-sm text-zinc-600 mt-1">Available for consultations, voice messages, and dedicated guidance throughout your entire event planning journey.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-8">
                <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-lg bg-zinc-100">
                  <img v-if="allImages[1]" :src="allImages[1]" alt="Event decor detail" referrerpolicy="no-referrer" width="300" height="375" class="w-full h-full object-cover" loading="lazy" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <div v-else class="w-full h-full bg-zinc-100"></div>
                </div>
                <div class="aspect-1/1 rounded-2xl overflow-hidden shadow-lg bg-zinc-100">
                  <img v-if="allImages[2]" :src="allImages[2]" alt="Event setup" referrerpolicy="no-referrer" width="300" height="300" class="w-full h-full object-cover" loading="lazy" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <div v-else class="w-full h-full bg-zinc-100"></div>
                </div>
              </div>
              <div class="space-y-4">
                <div class="aspect-1/1 rounded-2xl overflow-hidden shadow-lg bg-zinc-100">
                  <img v-if="allImages[3]" :src="allImages[3]" alt="Floral arrangement" referrerpolicy="no-referrer" width="300" height="300" class="w-full h-full object-cover" loading="lazy" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <div v-else class="w-full h-full bg-zinc-100"></div>
                </div>
                <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-lg bg-zinc-100">
                  <img v-if="allImages[4]" :src="allImages[4]" alt="Venue lighting" referrerpolicy="no-referrer" width="300" height="375" class="w-full h-full object-cover" loading="lazy" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <div v-else class="w-full h-full bg-zinc-100"></div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-24 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
              <UIcon name="i-lucide-layers" class="size-3.5" />
              <span>Our Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
              Comprehensive event planning & styling services
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              From concept creation to final clean-up, we handle every detail so you can enjoy your special celebration.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-zinc-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-party-popper" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-bold text-zinc-900 mb-3">Bridal Shower & Party Decor</h3>
                <p class="text-zinc-600 text-sm leading-relaxed mb-6">
                  Themed backdrops, custom balloon arches, floral installations, and cohesive color schemes tailored to your unique aesthetic.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:text-(--brand-dark)">
                <span>Enquire about parties</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-flower-2" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-bold text-zinc-900 mb-3">Wedding & Mehndi Styling</h3>
                <p class="text-zinc-600 text-sm leading-relaxed mb-6">
                  Exquisite room styling, traditional and modern mehndi setups, drapery, centerpieces, and romantic atmospheric lighting.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:text-(--brand-dark)">
                <span>Enquire about weddings</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-clipboard-check" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-bold text-zinc-900 mb-3">Day-of Coordination</h3>
                <p class="text-zinc-600 text-sm leading-relaxed mb-6">
                  Professional on-site coordination ensuring your schedule runs smoothly, timeline management, and calm problem-solving.
                </p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:text-(--brand-dark)">
                <span>Enquire about coordination</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="allImages.length >= 3" id="gallery" class="py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
              <UIcon name="i-lucide-image" class="size-3.5" />
              <span>Event Gallery</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
              Glimpses of our recent work
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              Explore real setups, balloon arches, floral arrangements, and event designs crafted by our team.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in allImages.slice(0, 9)" :key="idx" class="aspect-4/3 rounded-3xl overflow-hidden shadow-md bg-zinc-100 border border-zinc-200/60 group">
              <img :src="img" :alt="`${businessTitle} event setup ${idx + 1}`" referrerpolicy="no-referrer" width="400" height="300" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" loading="lazy" @error="($event.target as HTMLElement).style.display = 'none'" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-zinc-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 text-rose-300 text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-award" class="size-3.5" />
                <span>Why Clients Choose Us</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight">
                Trusted by clients for creativity & reliability
              </h2>
              <p class="text-zinc-300 text-base leading-relaxed">
                Reviewers consistently highlight our responsiveness, prompt setup times, and ability to bring intricate visions to life even on short notice.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-medium text-zinc-900 bg-white px-6 py-3 rounded-full hover:bg-zinc-100 transition-colors">
                  <span>Get in Touch Today</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-white/5 border border-white/10">
                <div class="size-10 rounded-xl bg-white/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-zap" class="size-5" />
                </div>
                <h3 class="text-lg font-semibold mb-2">Fast Turnaround</h3>
                <p class="text-sm text-zinc-400">Able to accommodate urgent requests and confirm detailed setups on short notice.</p>
              </div>

              <div class="p-6 rounded-2xl bg-white/5 border border-white/10">
                <div class="size-10 rounded-xl bg-white/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-message-circle" class="size-5" />
                </div>
                <h3 class="text-lg font-semibold mb-2">Top-Notch Communication</h3>
                <p class="text-sm text-zinc-400">Prompt responses to calls, texts, and voice messages throughout your planning process.</p>
              </div>

              <div class="p-6 rounded-2xl bg-white/5 border border-white/10">
                <div class="size-10 rounded-xl bg-white/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-palette" class="size-5" />
                </div>
                <h3 class="text-lg font-semibold mb-2">Creative Vision</h3>
                <p class="text-sm text-zinc-400">Meticulous attention to color coordination, flowers, balloons, and atmospheric lighting.</p>
              </div>

              <div class="p-6 rounded-2xl bg-white/5 border border-white/10">
                <div class="size-10 rounded-xl bg-white/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-shield-check" class="size-5" />
                </div>
                <h3 class="text-lg font-semibold mb-2">Calm Coordination</h3>
                <p class="text-sm text-zinc-400">Professional on-site team keeping everything running smoothly on your big day.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews -->
      <section id="reviews" class="py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
              <UIcon name="i-lucide-star" class="size-3.5" />
              <span>Customer Reviews</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
              Selected reviews from our clients
            </h2>
            <p class="text-zinc-600 text-base sm:text-lg">
              Read what our clients have to say about their experience working with {{ businessTitle }}.
            </p>
          </div>

          <div v-if="allReviews.length" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in allReviews" :key="review.id" class="bg-zinc-50/50 p-8 rounded-3xl border border-zinc-200/80 shadow-xs flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full overflow-hidden bg-zinc-200 shrink-0">
                      <img v-if="review.profilePicture" :src="review.profilePicture" :alt="review.name" referrerpolicy="no-referrer" width="40" height="40" class="w-full h-full object-cover" @error="($event.target as HTMLElement).style.display = 'none'" />
                      <div v-else class="w-full h-full bg-(--brand-soft) text-(--brand) font-semibold flex items-center justify-center text-sm">
                        {{ review.name.charAt(0) }}
                      </div>
                    </div>
                    <div>
                      <h3 class="font-semibold text-zinc-900 text-sm">{{ review.name }}</h3>
                      <p class="text-xs text-zinc-500">{{ review.when }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
                  </div>
                </div>

                <p class="text-zinc-700 text-sm leading-relaxed line-clamp-6">
                  "{{ review.text }}"
                </p>
              </div>

              <div v-if="review.ownerReply" class="mt-6 pt-4 border-t border-zinc-200/60 text-xs text-zinc-600 bg-white p-3.5 rounded-xl border border-zinc-200/40">
                <span class="font-semibold text-zinc-900 block mb-1">Response from the owner:</span>
                "{{ review.ownerReply }}"
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-zinc-500">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-24 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
              <UIcon name="i-lucide-clock" class="size-3.5" />
              <span>Opening Hours</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
              When we are available
            </h2>
            <p class="text-zinc-600 text-base">
              Get in touch during our weekly operating hours for consultations and bookings.
            </p>
          </div>

          <div v-if="activeHours" class="bg-white rounded-3xl border border-zinc-200 shadow-xs overflow-hidden divide-y divide-zinc-100">
            <div v-for="item in activeHours" :key="item.day" class="px-6 py-4 flex items-center justify-between text-sm" :class="{ 'bg-(--brand-soft)/50 font-medium': item.isToday }">
              <span class="flex items-center gap-2 text-zinc-900">
                <span>{{ item.day }}</span>
                <span v-if="item.isToday" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full">Today</span>
              </span>
              <span class="text-zinc-600">
                {{ item.times.join(', ') }}
              </span>
            </div>
          </div>
          <div v-else class="text-center py-8 text-zinc-500">
            Hours information is not currently available.
          </div>
        </div>
      </section>

      <!-- Location -->
      <section v-if="formattedAddress" class="py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-map-pin" class="size-3.5" />
                <span>Our Location</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
                Visit or contact us
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                {{ formattedAddress }}
              </p>

              <div class="space-y-4 pt-2">
                <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex items-center gap-3 text-zinc-700 hover:text-zinc-900">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <span class="font-medium">{{ businessPhone }}</span>
                </a>

                <a :href="externalMapUrl" target="_blank" rel="noopener noreferrer" class="flex items-center gap-3 text-zinc-700 hover:text-zinc-900">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-navigation" class="size-5" />
                  </div>
                  <span class="font-medium">Open directions in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden shadow-lg border border-zinc-200 bg-zinc-100">
                <iframe 
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Google Maps Location"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-24 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-mail" class="size-3.5" />
                <span>Get in Touch</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
                Let's plan your next event
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Ready to bring your vision to life? Fill out the form or reach out directly via phone or email to discuss your event requirements.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="businessPhone" class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-white border border-zinc-200 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-zinc-400 font-medium uppercase tracking-wider">Phone</span>
                    <a :href="`tel:${businessPhone}`" class="font-medium text-zinc-900 hover:text-(--brand)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div v-if="businessEmail" class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-white border border-zinc-200 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-zinc-400 font-medium uppercase tracking-wider">Email</span>
                    <a :href="`mailto:${businessEmail}`" class="font-medium text-zinc-900 hover:text-(--brand)">{{ businessEmail }}</a>
                  </div>
                </div>

                <div v-if="formattedAddress" class="flex items-center gap-3 text-zinc-700">
                  <div class="size-10 rounded-xl bg-white border border-zinc-200 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-zinc-400 font-medium uppercase tracking-wider">Location</span>
                    <span class="font-medium text-zinc-900">{{ formattedAddress }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-zinc-200 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-medium text-zinc-900">Your Name <span class="text-rose-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100" 
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      placeholder="Enter your name"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-medium text-zinc-900">Email Address <span class="text-rose-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254" 
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      placeholder="you@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-medium text-zinc-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone" 
                    maxlength="30" 
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                    placeholder="+92 ..."
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-zinc-900">Message & Event Details <span class="text-rose-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                    placeholder="Tell us about your event date, theme, guest count, and decor requirements..."
                  ></textarea>
                </div>

                <div v-if="formMessage" :class="formStatus === 'error' ? 'bg-red-50 text-red-800 border-red-200' : 'bg-emerald-50 text-emerald-800 border-emerald-200'" class="p-4 rounded-xl border text-sm" aria-live="polite">
                  {{ formMessage }}
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full inline-flex items-center justify-center gap-2 font-medium text-white bg-(--brand) px-8 py-4 rounded-xl hover:bg-(--brand-dark) transition-colors shadow-sm text-base"
                  >
                    <span>Send Enquiry</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="text-xs text-zinc-500 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-zinc-200 py-16 text-zinc-600 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <span class="font-serif text-xl font-bold text-zinc-900">{{ businessTitle }}</span>
            </div>
            <p class="text-zinc-600 text-sm max-w-sm leading-relaxed">
              Professional {{ businessCategory.toLowerCase() }} specializing in memorable celebrations, custom decor, floral styling, and complete event coordination.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="font-semibold text-zinc-900 text-xs uppercase tracking-wider">Navigation</h4>
            <ul class="space-y-2">
              <li><a href="#about" class="hover:text-zinc-900 transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-zinc-900 transition-colors">Offerings</a></li>
              <li><a href="#gallery" class="hover:text-zinc-900 transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="font-semibold text-zinc-900 text-xs uppercase tracking-wider">Contact & Location</h4>
            <ul class="space-y-2">
              <li v-if="businessPhone">
                <a :href="`tel:${businessPhone}`" class="hover:text-zinc-900 transition-colors">{{ businessPhone }}</a>
              </li>
              <li v-if="businessEmail">
                <a :href="`mailto:${businessEmail}`" class="hover:text-zinc-900 transition-colors">{{ businessEmail }}</a>
              </li>
              <li v-if="formattedAddress" class="text-zinc-500">
                {{ formattedAddress }}
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-200 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-zinc-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a :href="externalMapUrl" target="_blank" rel="noopener noreferrer" class="hover:text-zinc-900 transition-colors">Google Maps Profile</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex-1 inline-flex items-center justify-center gap-2 text-sm font-medium text-zinc-800 bg-zinc-100 py-3 rounded-xl border border-zinc-200">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call</span>
      </a>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center gap-2 text-sm font-medium text-white bg-(--brand) py-3 rounded-xl shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
