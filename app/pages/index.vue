<script setup lang="ts">
/**
 * S Event Planner - Bespoke Event Styling & Planning
 * Location: Rawalpindi, Pakistan
 */

definePageMeta({
  colorMode: 'light',
})

const business = {
  title: "S Event Planner",
  category: "Event planner",
  categories: ["Event planner"],
  address: "H no 61, S Event Planner, 43/13 St 2, Bilal Colony Shamsabad, Rawalpindi, 46000, Pakistan",
  complete_address: {
    street: "H no 61, 43/13 St 2",
    borough: "Bilal Colony Shamsabad",
    city: "Rawalpindi",
    postal_code: "46000",
    state: "",
    country: "PK"
  },
  phone: "+92 349 8949836",
  latitude: 33.6369909,
  longitude: 73.0978099,
  review_rating: 5,
  review_count: 22,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 1, "5": 21 },
  open_hours: {
    Monday: ["9:30 AM–10:30 PM"],
    Tuesday: ["9:30 AM–10:30 PM"],
    Wednesday: ["9:30 AM–10:30 PM"],
    Thursday: ["9:30 AM–10:30 PM"],
    Friday: ["9:30 AM–10:30 PM"],
    Saturday: ["9:30 AM–10:30 PM"],
    Sunday: ["9:30 AM–10:30 PM"]
  },
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfaXqN83roFUfVOXo-SAPSQ9Uql-hVg0nR1SIlR41ZbQWot8X8B9TQFADzwnMmZmlRQNa2UouCxOl1f_fizVhw78Nhh3tcT-kKsJhnghzNBLUWQchvZQCkOC_UdnKP2wpPJHeRiPw=w1200-k-no",
  user_reviews: [
    {
      Name: "Usema ishtiaq Baig",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVo7wOC0rlGDYKgltBw1VimFaxyvOObgu83Q971zXjMi1Nl5vywHg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I recently hosted a bridal shower with a theme centered around black, gold, and red, and I must say, the decorations done by Saba truly exceeded my expectations. The combination of balloons, flowers, and LED lighting worked seamlessly together to bring my vision to life.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLea5PmIPdKTgsrvaTwPCmijtuQjdz-j8dMdC4EPI_L5U_VeaK9ImrZE0VPxfZHUkG3CyK3HDaAC1w-lwB15kjCiPkKZ3AOyG98wu5eAbdVZ6AoS-gM9pZRJdDMzGpkp6p1IJcYE=w1200-k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcM0dkkmOHs3g0KCz6AjPSmMCQSnSYhuy5wYl03GyZ5drcrlaVYennoAfmW2ohWkuWGp2Y--R2ob_uyE7uZUatZV_nDBuUn-lM-MShAGQQ7_65pd8ikhHm3VPFS6OCJiUqKlUZl=w1200-k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLe71CMt6sFLmJslkK2GYNJApnOKu4Dvm2C-MM2iMQQUZ45y9nIW1IbUZPMKUo-G7yPhSNHafJZshAM-DcT-ie-4KzJ0yplWphQCwPiBM6EcmUVIfs-zsocCCsp1bwB2aZ1IZzE=w1200-k-no"
      ],
      published_at: "2024-03-06T08:04:22.021281Z"
    },
    {
      Name: "Mishma Azfar",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUvwG7eyCwT8QDZfChncwIP1UUv1vO9Cy37rtWF0b-Yds3qjZo2=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Their service is incredible! I asked them to create a circular arch, half adorned with flowers and the other half with rose gold balloons. They brought our vision to life perfectly!",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLc4l1FEAo5ug663M3FhzQoFo4FxrlgB2kwbh9z1C6GzX7hXbrQUvVNkLQeNTKmxo8tYNGg1tc2UnR_GKNnVSr34nTS-FOtq3TusB3eHiqbxRhgZy8mQ8igQ21-GkuS_aPIKFTFX=w1200-k-no"
      ],
      published_at: "2024-10-30T15:31:33.754008Z"
    },
    {
      Name: "unique jewellery",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJCdqmM5zCSOxmdxXhLsWty3SDhBeDHWcXCoIDN6i2NeQpv8w=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "One of the best decisions we could have made for our daughter's first birthday. Saba was available for texts and calls whenever we had questions and her team stayed professional and calm.",
      published_at: "2023-07-15T15:32:31.230085Z"
    }
  ],
  link: "https://www.google.com/maps/place/S+Event+Planner/data=!4m7!3m6!1s0x24340afe72f2be5:0xd9788ee22d59d1dd!8m2!3d33.6369909!4d73.0978099",
  place_id: "ChIJ5Ssv569AQwIR3dFZLeKOeNk"
}

// Brand Styles
const brandStyles = {
  '--brand': '#C5A059', // Elegant Gold
  '--brand-dark': '#A68648',
  '--brand-soft': '#FBF8F1',
  '--brand-ink': '#7A5F29'
}

// State
const isMenuOpen = ref(false)
const currentDay = ref<string | null>(null)
const mounted = ref(false)

// Computed
const telLink = computed(() => `tel:${business.phone.replace(/[^\d+]/g, '')}`)
const directionsLink = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`)

const formattedAddress = computed(() => {
  const { street, borough, city, postal_code, country } = business.complete_address
  return [street, borough, city, postal_code, country].filter(Boolean).join(', ')
})

const galleryImages = computed(() => {
  const imgs: { url: string, alt: string, author?: string }[] = []
  business.user_reviews.forEach(review => {
    if (review.Images) {
      review.Images.forEach(imgUrl => {
        imgs.push({ url: imgUrl, alt: `Event decoration shared by ${review.Name}`, author: review.Name })
      })
    }
  })
  return imgs.slice(0, 9)
})

const services = [
  { title: 'Wedding Decor', description: 'Specializing in stunning Mehndi setups and elegant room decorations for your big day.' },
  { title: 'Bridal Showers', description: 'Bespoke themes featuring custom balloon arrangements and floral centerpieces.' },
  { title: 'Birthday Parties', description: 'Full planning and coordination for first birthdays and milestones.' },
  { title: 'Balloon & Floral Art', description: 'Creative circular arches, LED lighting, and vibrant floral designs.' }
]

// Lifecycle
onMounted(() => {
  mounted.value = true
  try {
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch (e) {
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | Premium Event Planning in Rawalpindi`,
  description: `Professional event styling and coordination in Rawalpindi. Specializing in weddings, bridal showers, and birthdays with bespoke floral and balloon decor.`,
  ogTitle: `${business.title} | Event Planner Rawalpindi`,
  ogDescription: `Transform your special moments with Saba's creative event planning. 5.0 rated service in Bilal Colony Shamsabad.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
])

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

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleEsc = (e: KeyboardEvent) => {
  if (e.key === 'Escape') closeMenu()
}

onMounted(() => window.addEventListener('keydown', handleEsc))
onUnmounted(() => window.removeEventListener('keydown', handleEsc))
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white font-sans text-gray-900 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-gray-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-serif font-bold tracking-tight text-gray-900">{{ business.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex md:items-center md:gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <a :href="telLink" class="inline-flex items-center justify-center rounded-full bg-(--brand) px-5 py-2.5 text-sm font-semibold text-white shadow-sm hover:bg-(--brand-dark) transition-all focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)">
            Call to Book
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button"
          class="inline-flex items-center justify-center rounded-md p-2 text-gray-600 hover:bg-gray-50 md:hidden"
          @click="toggleMenu"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 translate-y-1"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 translate-y-1"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full z-50 bg-white p-4 shadow-xl md:hidden border-t border-gray-100">
          <div class="flex flex-col gap-4">
            <a href="#about" @click="closeMenu" class="text-base font-medium text-gray-900 py-2">About</a>
            <a href="#services" @click="closeMenu" class="text-base font-medium text-gray-900 py-2">Services</a>
            <a href="#reviews" @click="closeMenu" class="text-base font-medium text-gray-900 py-2">Reviews</a>
            <a href="#contact" @click="closeMenu" class="text-base font-medium text-gray-900 py-2">Contact</a>
            <a :href="telLink" class="inline-flex items-center justify-center rounded-lg bg-(--brand) px-4 py-3 text-base font-semibold text-white shadow-sm">
              Call Now: {{ business.phone }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-white pt-16 pb-24 sm:pt-24 sm:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-7">
              <UBadge variant="soft" color="neutral" class="mb-6 rounded-full px-3 py-1 text-sm font-semibold tracking-wide uppercase text-(--brand-ink) bg-(--brand-soft)">
                {{ business.category }}
              </UBadge>
              <h1 class="text-balance text-4xl font-serif font-bold tracking-tight text-gray-900 sm:text-6xl">
                Making Your Special Moments <span class="text-(--brand-ink)">Truly Unforgettable</span>
              </h1>
              <p class="mt-6 text-pretty text-lg leading-8 text-gray-600 max-w-2xl">
                Bespoke event planning and decoration in {{ business.complete_address.city }}. From dream-like bridal showers to grand birthday celebrations, we bring your vision to life with stunning floral art and creative styling.
              </p>
              
              <div class="mt-4 flex items-center gap-2">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-medium text-gray-900">{{ business.review_rating }}.0 Rating</span>
                <span class="text-gray-300">|</span>
                <span class="text-sm text-gray-500">{{ business.review_count }} Verified Google Reviews</span>
              </div>

              <div class="mt-10 flex flex-wrap items-center gap-4">
                <a :href="telLink" class="rounded-full bg-(--brand) px-8 py-4 text-base font-bold text-white shadow-lg hover:bg-(--brand-dark) transition-all focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) active:scale-95">
                  Start Planning
                </a>
                <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="rounded-full border border-gray-200 bg-white px-8 py-4 text-base font-bold text-gray-700 shadow-sm hover:bg-gray-50 transition-all active:scale-95">
                  Visit Our Studio
                </a>
              </div>
            </div>
            <div class="mt-16 lg:mt-0 lg:col-span-5 relative">
              <div class="relative aspect-square overflow-hidden rounded-2xl bg-gray-100 shadow-2xl transition-transform hover:scale-[1.02] duration-500 motion-reduce:hover:scale-100">
                <img 
                  :src="business.thumbnail" 
                  :alt="`${business.title} Event Decor`"
                  class="h-full w-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  @error="(e) => (e.target as HTMLElement).parentElement?.remove()"
                >
              </div>
              <!-- Floating Highlight -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl border border-gray-100 hidden sm:block">
                <div class="flex items-center gap-3">
                  <div class="rounded-full bg-emerald-50 p-2 text-emerald-600">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-gray-900">Highly Recommended</p>
                    <p class="text-xs text-gray-500">by 20+ Happy Clients</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-gray-100 bg-gray-50/50">
        <div class="mx-auto max-w-7xl px-4 py-8 sm:px-6 lg:px-8">
          <dl class="grid grid-cols-2 gap-y-8 gap-x-4 md:grid-cols-4 lg:gap-12">
            <div class="flex flex-col items-center border-r border-gray-200 last:border-0 md:items-start">
              <dt class="text-sm font-medium text-gray-500">Service Area</dt>
              <dd class="mt-1 text-base font-semibold text-gray-900">{{ business.complete_address.city }}</dd>
            </div>
            <div class="flex flex-col items-center border-r border-gray-200 last:border-0 md:items-start">
              <dt class="text-sm font-medium text-gray-500">Customer Rating</dt>
              <dd class="mt-1 flex items-center gap-1.5 text-base font-semibold text-gray-900">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-current" />
                5.0 Overall
              </dd>
            </div>
            <div class="flex flex-col items-center border-r border-gray-200 last:border-0 md:items-start">
              <dt class="text-sm font-medium text-gray-500">Experience</dt>
              <dd class="mt-1 text-base font-semibold text-gray-900">Full-Service Styling</dd>
            </div>
            <div class="flex flex-col items-center last:border-0 md:items-start">
              <dt class="text-sm font-medium text-gray-500">Availability</dt>
              <dd class="mt-1 text-base font-semibold text-gray-900">
                <span v-if="mounted && currentDay">{{ business.open_hours[currentDay as keyof typeof business.open_hours][0] }}</span>
                <span v-else>Open Daily</span>
              </dd>
            </div>
          </dl>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24 sm:py-32 overflow-hidden">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row items-center gap-16">
            <div class="flex-1 space-y-8">
              <h2 class="text-3xl font-serif font-bold tracking-tight text-gray-900 sm:text-4xl">Creative Expertise Meets Personalized Coordination</h2>
              <div class="space-y-4 text-lg text-gray-600">
                <p>
                  At {{ business.title }}, we believe every milestone deserves a celebration that reflects your personality. Led by Saba, our team specializes in intricate decorations that turn ordinary spaces into magical settings.
                </p>
                <p>
                  Reviewers frequently mention our professional "day-of coordination" and "top-notch communication," ensuring that you stay stress-free while we handle the details. Whether it's vibrant Mehndi colors or elegant bridal themes, our creativity has no bounds.
                </p>
              </div>
              <ul class="grid grid-cols-1 gap-4 sm:grid-cols-2">
                <li v-for="item in ['Professional Coordination', 'Custom Balloon Arches', 'Floral Arrangements', 'Themed LED Lighting']" :key="item" class="flex items-center gap-3">
                  <div class="flex h-6 w-6 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-base font-medium text-gray-700">{{ item }}</span>
                </li>
              </ul>
            </div>
            <div class="flex-1 w-full relative">
              <div class="relative rounded-2xl bg-gray-100 p-2 shadow-sm">
                <img 
                  :src="galleryImages[0]?.url" 
                  alt="Elegant event setup by S Event Planner"
                  class="rounded-xl w-full aspect-[4/3] object-cover shadow-inner"
                  loading="lazy"
                  @error="(e) => (e.target as HTMLElement).parentElement?.remove()"
                >
                <div class="absolute -top-4 -right-4 h-24 w-24 bg-(--brand-soft) rounded-full -z-10"></div>
                <div class="absolute -bottom-4 -left-4 h-32 w-32 bg-gray-50 rounded-full -z-10"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-gray-50 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto">
            <h2 class="text-3xl font-serif font-bold tracking-tight text-gray-900 sm:text-4xl">Our Planning Services</h2>
            <p class="mt-4 text-lg text-gray-600">Tailored solutions for every occasion, handled with meticulous attention to detail.</p>
          </div>
          <div class="mt-16 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div v-for="service in services" :key="service.title" class="group relative bg-white p-8 rounded-2xl shadow-sm border border-gray-100 transition-all hover:shadow-md hover:-translate-y-1 duration-300">
              <div class="inline-flex h-12 w-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-6 transition-colors group-hover:bg-(--brand) group-hover:text-white">
                <UIcon :name="service.title.includes('Wedding') ? 'i-lucide-heart' : service.title.includes('Birthday') ? 'i-lucide-cake' : 'i-lucide-sparkles'" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">{{ service.title }}</h3>
              <p class="mt-3 text-base text-gray-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" class="py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div>
              <h2 class="text-3xl font-serif font-bold tracking-tight text-gray-900 sm:text-4xl">Our Portfolio</h2>
              <p class="mt-4 text-lg text-gray-600">Glimpses of real events styled by our team.</p>
            </div>
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-sm font-semibold text-(--brand-ink) hover:underline flex items-center gap-1">
              View more on Google Maps <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group aspect-square overflow-hidden rounded-xl bg-gray-100">
              <img 
                :src="img.url" 
                :alt="img.alt"
                class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                @error="(e) => (e.target as HTMLElement).parentElement?.remove()"
              >
              <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <p class="text-xs font-medium text-white">Shared by {{ img.author }}</p>
              </div>
            </div>
          </div>
          <p class="mt-6 text-center text-sm text-gray-500 italic">Photos shared by guests on Google Reviews</p>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 bg-white py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <div class="lg:col-span-4">
              <h2 class="text-3xl font-serif font-bold tracking-tight text-gray-900 sm:text-4xl">Client Stories</h2>
              <p class="mt-4 text-lg text-gray-600">We are honored to have earned a perfect 5.0 rating from our wonderful clients.</p>
              
              <div class="mt-8 p-6 rounded-2xl bg-gray-50">
                <div class="flex items-center gap-4">
                  <span class="text-5xl font-bold text-gray-900">5.0</span>
                  <div>
                    <div class="flex items-center text-amber-500">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                    </div>
                    <p class="text-sm font-medium text-gray-500 mt-1">{{ business.review_count }} total reviews</p>
                  </div>
                </div>
                
                <div class="mt-6 space-y-3">
                  <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="flex items-center gap-3">
                    <span class="text-xs font-medium text-gray-600 w-2">{{ star }}</span>
                    <div class="h-2 flex-1 rounded-full bg-gray-200 overflow-hidden">
                      <div 
                        class="h-full bg-amber-500 rounded-full"
                        :style="{ width: `${star === 5 ? (business.reviews_per_rating['5'] / business.review_count) * 100 : (business.reviews_per_rating[star.toString() as keyof typeof business.reviews_per_rating] / business.review_count) * 100}%` }"
                      ></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="mt-16 lg:mt-0 lg:col-span-8">
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div v-for="review in business.user_reviews" :key="review.Name" class="flex flex-col bg-white p-6 rounded-2xl border border-gray-100 shadow-sm">
                  <div class="flex items-center gap-3 mb-4">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <p class="text-sm font-bold text-gray-900">{{ review.Name }}</p>
                      <div class="flex text-amber-500 mt-0.5">
                        <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                      </div>
                    </div>
                  </div>
                  <blockquote class="flex-1">
                    <p class="text-sm leading-relaxed text-gray-600 italic line-clamp-4">"{{ review.Description }}"</p>
                  </blockquote>
                  <p class="mt-4 text-xs font-medium text-gray-400">
                    {{ new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(review.published_at)) }}
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Visit Section -->
      <section class="bg-gray-50 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-start">
            <div>
              <h2 class="text-3xl font-serif font-bold tracking-tight text-gray-900">Visit Our Studio</h2>
              <p class="mt-4 text-lg text-gray-600">Located in the heart of {{ business.complete_address.city }}, we invite you to discuss your next big event.</p>
              
              <div class="mt-10 space-y-8">
                <div class="flex gap-4">
                  <div class="flex-shrink-0 h-10 w-10 flex items-center justify-center rounded-full bg-white text-(--brand-ink) shadow-sm border border-gray-100">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-gray-900">Address</h3>
                    <p class="mt-1 text-gray-600">{{ formattedAddress }}</p>
                    <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="mt-2 inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline">
                      Get Directions <UIcon name="i-lucide-arrow-right" class="size-4 ml-1" />
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex-shrink-0 h-10 w-10 flex items-center justify-center rounded-full bg-white text-(--brand-ink) shadow-sm border border-gray-100">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div class="w-full">
                    <h3 class="text-base font-bold text-gray-900">Opening Hours</h3>
                    <div class="mt-4 grid grid-cols-1 gap-2 max-w-sm">
                      <div v-for="(hours, day) in business.open_hours" :key="day" 
                           class="flex items-center justify-between py-2 border-b border-gray-100 last:border-0"
                           :class="{ 'font-bold text-(--brand-ink)': currentDay === day }">
                        <span class="text-sm">{{ day }}</span>
                        <span class="text-sm font-medium">{{ hours[0] }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="mt-16 lg:mt-0 h-full min-h-[400px] rounded-2xl overflow-hidden shadow-sm border-4 border-white">
              <iframe
                class="w-full h-full min-h-[400px] border-0"
                :title="`Map of ${business.title}`"
                :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                referrerpolicy="no-referrer-when-downgrade"
                loading="lazy"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Final CTA Section -->
      <section id="contact" class="scroll-mt-24 py-24 sm:py-32 bg-white">
        <div class="mx-auto max-w-5xl px-4 sm:px-6 lg:px-8 text-center">
          <div class="rounded-3xl bg-(--brand) p-12 sm:p-20 shadow-2xl relative overflow-hidden">
            <div class="relative z-10">
              <h2 class="text-3xl font-serif font-bold tracking-tight text-white sm:text-5xl">Ready to Start Planning?</h2>
              <p class="mt-6 text-lg text-white/90 max-w-2xl mx-auto">
                Whether you have a complete vision or just the seed of an idea, we're here to help you cultivate it into an unforgettable event.
              </p>
              <div class="mt-10 flex flex-col sm:flex-row items-center justify-center gap-4">
                <a :href="telLink" class="w-full sm:w-auto inline-flex items-center justify-center rounded-full bg-white px-8 py-4 text-base font-bold text-(--brand-ink) shadow-lg hover:bg-gray-50 transition-all active:scale-95">
                  <UIcon name="i-lucide-phone" class="mr-2 size-5" /> {{ business.phone }}
                </a>
                <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center rounded-full bg-(--brand-dark) px-8 py-4 text-base font-bold text-white border border-white/20 hover:bg-black/10 transition-all active:scale-95">
                   Find Us in Shamsabad
                </a>
              </div>
            </div>
            <!-- Decorative bloat-free element -->
            <div class="absolute -top-24 -right-24 h-64 w-64 bg-white/10 rounded-full blur-3xl"></div>
            <div class="absolute -bottom-24 -left-24 h-64 w-64 bg-black/10 rounded-full blur-3xl"></div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-gray-100 bg-white py-12 sm:py-20">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12">
          <div class="md:col-span-2">
            <span class="text-2xl font-serif font-bold text-gray-900">{{ business.title }}</span>
            <p class="mt-4 text-base text-gray-500 max-w-sm">
              Creative event planning and bespoke decorations. Dedicated to providing stunning visuals and professional coordination in {{ business.complete_address.city }}.
            </p>
            <div class="mt-6 flex items-center gap-4">
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-gray-400 hover:text-(--brand-ink)">
                <UIcon name="i-lucide-map" class="size-6" />
                <span class="sr-only">Google Maps</span>
              </a>
            </div>
          </div>
          <div>
            <h4 class="text-sm font-bold uppercase tracking-wider text-gray-900">Quick Links</h4>
            <ul class="mt-6 space-y-4">
              <li><a href="#about" class="text-base text-gray-500 hover:text-(--brand-ink)">About Our Studio</a></li>
              <li><a href="#services" class="text-base text-gray-500 hover:text-(--brand-ink)">Planning Services</a></li>
              <li><a href="#reviews" class="text-base text-gray-500 hover:text-(--brand-ink)">Client Reviews</a></li>
              <li><a href="#contact" class="text-base text-gray-500 hover:text-(--brand-ink)">Contact Us</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-sm font-bold uppercase tracking-wider text-gray-900">Contact</h4>
            <ul class="mt-6 space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-gray-400 mt-0.5" />
                <a :href="telLink" class="text-base text-gray-500 hover:text-(--brand-ink)">{{ business.phone }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-gray-400 mt-0.5" />
                <span class="text-base text-gray-500">{{ formattedAddress }}</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="mt-12 border-t border-gray-100 pt-8 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-sm text-gray-400">© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p class="text-xs text-gray-300">Images shared by customers in Google Reviews.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --brand: #C5A059;
  --brand-dark: #A68648;
  --brand-soft: #FBF8F1;
  --brand-ink: #7A5F29;
}

body {
  @apply antialiased;
}

.font-serif {
  font-family: ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
}
</style>
</script>
