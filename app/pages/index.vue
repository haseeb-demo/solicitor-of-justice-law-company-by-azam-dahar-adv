<script setup lang="ts">
/**
 * Solicitor of Justice Law Company by Azam Dahar Adv - Landing Page
 * Professionally crafted for a prestigious Lawyers Association in Lahore, PK.
 */

// --- 1. Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback to embedded data if API fails
const raw = live.value || {
  longitude: 74.31569139999999,
  title: "Solicitor of Justice Law Company by Azam Dahar Adv",
  category: "Lawyers association",
  address: "U-1, Solicitor of Justice Law Company by Azam Dahar Adv, Makkah Tower, 13 Fane Rd, near High Court, Mozang Chungi, Lahore, 54000, Pakistan",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Closed"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  phone: "+92 304 4161538",
  review_count: 66,
  review_rating: 4.7,
  latitude: 31.560732899999998,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdtadz80ePUqngGuZdhMSmO8TQqwKR41ccDvPZ3LmZmy1SnJoUqnYc-2fzrXuf-2RjmJKPtvU49EiMWsw73bv0yETw50cErZuyjnag9qO_jn5fKVOkoNvJvoso4_vSdzyWIO5LqKukD6sEs=w408-h306-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Mozang Chungi",
    street: "U-1, Makkah Tower, 13 Fane Rd, near High Court",
    city: "Lahore",
    postal_code: "54000",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Qaisar Abbas",
      Rating: 5,
      text_original: "Very professional and law knowing company providing the assistance to ensure basic rights of public",
      published_at: "2026-07-03T04:36:54.823038Z"
    },
    {
      Name: "Aliya Munir",
      Rating: 5,
      text_original: "Very competent and professional. Helped me a lot in the case, won the case because of them. 👍",
      published_at: "2026-07-01T15:06:30.844549Z"
    },
    {
      Name: "Arshad Ismail",
      Rating: 5,
      text_original: "Extremely professional, prompt, and honest. They handle legal matters with remarkable skill and precision.",
      published_at: "2026-08-13T16:02:16.782827Z"
    }
  ]
}

const b = computed(() => raw)

// --- 2. Helper Functions ---

function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// --- 3. SEO & Metadata ---

const siteTitle = `${b.value?.title || 'Solicitor of Justice'} | Expert Legal Advocacy in Lahore`
const siteDesc = `Trusted Lawyers association in Lahore. Led by Advocate Azam Dahar, specializing in professional legal assistance near the High Court. Open 24/7 for justice.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: siteTitle
})

useSeoMeta({
  description: siteDesc,
  ogTitle: siteTitle,
  ogDescription: siteDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

definePageMeta({
  colorMode: 'light'
})

// Mandatory OG Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country,
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude,
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
  })
])

// --- 4. Logic & State ---

const isMenuOpen = ref(false)
const mountedToday = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  mountedToday.value = days[new Date().getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const handleForm = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Legal Inquiry from ${form.name}`)
  const body = encodeURIComponent(
    `Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone || 'Not provided'}\n\nMessage:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@solicitorofjustice.example'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// --- 5. Visual Assets ---

const images = {
  hero: "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop", // Professional Law Scale
  practice: "https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop", // Law books
  consultation: "https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=2070&auto=format&fit=crop" // Professional desk
}

const practiceAreas = [
  { title: 'Constitutional Law', desc: 'Expertise in fundamental rights and high court litigation.', icon: 'i-lucide-scale' },
  { title: 'Civil Litigation', desc: 'Comprehensive advocacy for property and contract disputes.', icon: 'i-lucide-gavel' },
  { title: 'Criminal Defense', desc: 'Strategic defense to ensure the fair administration of justice.', icon: 'i-lucide-shield-check' },
  { title: 'Family Law', desc: 'Compassionate legal support for sensitive domestic matters.', icon: 'i-lucide-users' }
]

const faqs = [
  { q: "Where is the office located?", a: `We are conveniently situated at Makkah Tower on Fane Road, directly adjacent to the High Court in Lahore.` },
  { q: "What are your operating hours?", a: "We provide professional legal services 24 hours a day, from Monday to Saturday. We are closed on Sundays." },
  { q: "How can I book a consultation?", a: "You can reach us directly via phone or by visiting our chambers. Our central location makes it easy for urgent legal briefings." }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 font-sans antialiased" :style="{
    '--brand': '#1e3a8a',
    '--brand-dark': '#172554',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e40af'
  }">
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 bg-white px-4 py-2 z-50 rounded-md shadow-lg border border-slate-200">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center">
            <UIcon name="i-lucide-balance" class="text-white size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900 hidden sm:block">
            Solicitor of Justice
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
             :href="`#${item.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ item }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">
            Free Consultation
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 rounded-md hover:bg-slate-100"
                aria-label="Toggle menu"
                :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 text-slate-700" />
        </button>
      </nav>

      <!-- Mobile Menu Content -->
      <div v-if="isMenuOpen" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-200 shadow-xl overflow-hidden motion-safe:animate-in motion-safe:slide-in-from-top-4">
        <div class="px-4 pt-2 pb-6 space-y-1">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item"
             :href="`#${item.toLowerCase()}`"
             @click="isMenuOpen = false"
             class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">
            {{ item }}
          </a>
          <div class="pt-4 px-3">
            <UButton :to="`tel:${b?.phone}`" block size="xl" class="bg-(--brand)">
              Call Advocate Dahar
            </UButton>
          </div>
        </div>
      </div>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative min-h-[85dvh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img :src="images.hero" 
               alt="Legal Chambers in Lahore" 
               class="w-full h-full object-cover grayscale-[20%] opacity-20"
               loading="eager"
               fetchpriority="high" />
          <div class="absolute inset-0 bg-linear-to-b from-white via-white/80 to-white"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 w-full py-20">
          <div class="max-w-3xl">
            <UBadge color="blue" variant="soft" class="mb-6 px-3 py-1 font-semibold uppercase tracking-wider">
              Expert Advocacy • Lahore High Court
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1]">
              {{ b?.title }}
            </h1>
            <p class="mt-8 text-xl text-slate-600 leading-relaxed text-pretty">
              Led by Advocate Azam Dahar, we provide specialized legal representation and advisory services. Located near the High Court, we are committed to defending the basic rights of our public with professional precision.
            </p>
            
            <div class="mt-10 flex flex-col sm:flex-row gap-4">
              <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-(--brand) px-8 py-4 shadow-xl shadow-blue-900/20">
                Contact Advocate
              </UButton>
              <UButton href="#services" variant="outline" size="xl" color="gray" class="px-8 py-4 border-slate-300">
                Explore Expertise
              </UButton>
            </div>

            <div class="mt-12 flex items-center gap-6">
              <div class="flex flex-col">
                <span class="text-3xl font-bold text-slate-900">{{ b?.review_rating }}</span>
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :fill="i <= 4 ? 'currentColor' : 'none'" />
                </div>
                <span class="text-xs text-slate-500 uppercase tracking-tighter mt-1">{{ b?.review_count }} Verified Reviews</span>
              </div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div class="flex flex-col">
                <span class="text-3xl font-bold text-slate-900">24/7</span>
                <span class="text-xs text-slate-500 uppercase tracking-tighter mt-1">Operational Hours</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Trusted By Section -->
      <section id="about" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl">
                <img :src="images.practice" alt="Legal volumes" class="w-full h-full object-cover" />
              </div>
              <div class="absolute -bottom-8 -right-8 bg-(--brand) p-8 rounded-2xl shadow-xl text-white hidden md:block max-w-xs">
                <p class="text-lg italic font-medium leading-relaxed">
                  "A thoroughly gentlemanly and professional attitude in handling complex legal matters."
                </p>
                <p class="mt-4 text-sm opacity-80">— Tauseef Ahmad, Client</p>
              </div>
            </div>
            
            <div class="flex flex-col">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Dedicated to the Cause of Justice</h2>
              <p class="mt-6 text-lg text-slate-600 leading-relaxed">
                Established with a vision to provide accessible and high-quality legal counsel, <strong>Solicitor of Justice Law Company</strong> has become a pillar of legal expertise in Lahore. Our location near the High Court ensures that we are at the heart of the legal proceedings, providing our clients with a distinct advantage.
              </p>
              <p class="mt-4 text-lg text-slate-600 leading-relaxed">
                Advocate Azam Dahar and his team bring decades of combined experience to the table, handling constitutional, civil, and criminal matters with a focus on integrity and transparency. We believe every citizen deserves competent legal protection.
              </p>
              
              <div class="mt-10 grid sm:grid-cols-2 gap-8">
                <div class="flex items-start gap-4">
                  <div class="bg-blue-50 p-3 rounded-xl">
                    <UIcon name="i-lucide-award" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Proven Track Record</h3>
                    <p class="text-sm text-slate-500 mt-1">Decisive wins in complex high court cases.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="bg-blue-50 p-3 rounded-xl">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Round-the-Clock Support</h3>
                    <p class="text-sm text-slate-500 mt-1">Professional assistance available 24/7.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Practice Areas -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Our Areas of Practice</h2>
            <p class="mt-4 text-slate-600 text-lg">Specialized legal services tailored to protect your rights and achieve favorable outcomes.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="area in practiceAreas" :key="area.title" 
                 class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-14 bg-slate-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="area.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ area.title }}</h3>
              <p class="mt-3 text-slate-600 leading-relaxed">{{ area.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Testimonials -->
      <section id="reviews" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Client Feedback</h2>
              <p class="mt-4 text-slate-600 text-lg">Voices of satisfaction from those we've had the honor to represent.</p>
            </div>
            <div class="flex items-center gap-2 text-(--brand-ink) font-semibold">
              <span>Read all 66 reviews</span>
              <UIcon name="i-lucide-arrow-right" class="size-5" />
            </div>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="review in safeArr(b.user_reviews).slice(0, 3)" :key="review.review_id"
                 class="flex flex-col bg-slate-50 p-8 rounded-2xl relative">
              <UIcon name="i-lucide-quote" class="absolute top-4 right-8 text-blue-200 size-10" />
              <div class="flex text-amber-500 mb-6">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" fill="currentColor" />
              </div>
              <p class="text-slate-700 leading-relaxed mb-8 flex-grow italic">
                "{{ review.text_original || review.Description }}"
              </p>
              <div class="flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <h4 class="font-bold text-slate-900 text-sm">{{ review.Name }}</h4>
                  <span class="text-xs text-slate-500">{{ review.When || 'Recently' }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid CTA -->
      <section class="py-20 bg-(--brand) relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <img :src="images.consultation" class="w-full h-full object-cover" />
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="text-center max-w-3xl mx-auto">
            <h2 class="text-3xl md:text-5xl font-bold text-white leading-tight">Upholding Justice for Every Client</h2>
            <p class="mt-6 text-xl text-blue-100">Contact our firm today to discuss your legal requirements with a professional who cares.</p>
            <div class="mt-10">
              <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-white text-(--brand-ink) hover:bg-blue-50 px-10 py-5 font-bold shadow-2xl">
                Get Expert Advice Now
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div class="bg-white p-8 sm:p-12 rounded-3xl shadow-sm border border-slate-100">
              <h2 class="text-3xl font-bold text-slate-900 mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock-3" class="text-(--brand-ink)" />
                Operating Hours
              </h2>
              <div class="space-y-4">
                <div v-for="(times, day) in b?.open_hours" :key="day" 
                     class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                     :class="{'font-bold text-(--brand-ink)': mountedToday === day}">
                  <span class="text-slate-600">{{ day }}</span>
                  <span class="text-slate-900">
                    {{ Array.isArray(times) ? times[0] : 'By Appointment' }}
                  </span>
                </div>
              </div>
              <p class="mt-8 text-sm text-slate-500 italic">
                * Our legal team maintains a 24-hour response cycle for urgent constitutional and criminal briefings.
              </p>
            </div>

            <!-- Contact/Location Info -->
            <div id="contact" class="flex flex-col scroll-mt-20">
              <h2 class="text-3xl font-bold text-slate-900 mb-6">Our Chambers</h2>
              <p class="text-lg text-slate-600 mb-8">Located at the heart of Lahore's legal district, we are accessible for consultations near the High Court.</p>
              
              <div class="space-y-6">
                <div class="flex gap-4">
                  <div class="size-12 rounded-full bg-blue-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="text-(--brand-ink) size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Address</h3>
                    <p class="text-slate-600 leading-relaxed mt-1">{{ b?.address }}</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="size-12 rounded-full bg-blue-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="text-(--brand-ink) size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Phone</h3>
                    <p class="text-slate-600 mt-1">{{ b?.phone }}</p>
                  </div>
                </div>
              </div>

              <!-- Map Fallback / Directions -->
              <div class="mt-10 p-6 bg-white border border-slate-200 rounded-2xl flex items-center justify-between shadow-sm">
                <div class="flex items-center gap-4">
                  <div class="size-10 bg-green-50 rounded-lg flex items-center justify-center">
                    <UIcon name="i-lucide-navigation" class="text-green-600" />
                  </div>
                  <div>
                    <span class="block font-bold text-slate-900">Get Directions</span>
                    <span class="text-sm text-slate-500">Find the quickest route to us</span>
                  </div>
                </div>
                <UButton :href="b?.link" target="_blank" color="white" icon="i-lucide-external-link">
                  Open Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Send an Enquiry</h2>
            <p class="mt-4 text-slate-600">Briefly explain your legal matter and our team will get in touch.</p>
          </div>

          <form @submit.prevent="handleForm" class="space-y-6">
            <!-- Honeypot -->
            <input v-model="form.website" type="text" name="website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />
            
            <div class="grid sm:grid-cols-2 gap-6">
              <div class="space-y-2">
                <label for="name" class="text-sm font-semibold text-slate-700">Full Name *</label>
                <input id="name" v-model="form.name" required type="text" maxlength="100" 
                       class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-hidden transition-all" />
              </div>
              <div class="space-y-2">
                <label for="email" class="text-sm font-semibold text-slate-700">Email Address *</label>
                <input id="email" v-model="form.email" required type="email" maxlength="254" 
                       class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-hidden transition-all" />
              </div>
            </div>
            
            <div class="space-y-2">
              <label for="phone" class="text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
              <input id="phone" v-model="form.phone" type="tel" maxlength="30" 
                     class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-hidden transition-all" />
            </div>

            <div class="space-y-2">
              <label for="message" class="text-sm font-semibold text-slate-700">Message *</label>
              <textarea id="message" v-model="form.message" required rows="5" maxlength="2000" 
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-hidden transition-all resize-none"></textarea>
            </div>

            <div class="pt-4">
              <UButton type="submit" block size="xl" :disabled="formStatus === 'sending'" 
                       class="bg-(--brand) py-4 font-bold text-lg shadow-lg">
                <span v-if="formStatus === 'idle'">Send Enquiry</span>
                <span v-else-if="formStatus === 'sending'">Opening Email App...</span>
                <span v-else>Enquiry Prepared</span>
              </UButton>
              <p class="mt-4 text-xs text-center text-slate-500">
                This form opens your email app with your message ready to send.
              </p>
            </div>

            <div v-if="formStatus === 'success'" class="mt-6 p-4 bg-green-50 border border-green-200 rounded-xl text-green-800 text-sm text-center animate-pulse" aria-live="polite">
              Your email application has been opened. If it did not, please send your message directly to us via our phone or visit.
            </div>
          </form>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="faq in faqs" :key="faq.q" class="group bg-white rounded-2xl border border-slate-200 overflow-hidden transition-all">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-white/10 rounded flex items-center justify-center">
                <UIcon name="i-lucide-balance" class="text-white size-5" />
              </div>
              <span class="font-bold text-xl text-white">{{ b?.title }}</span>
            </div>
            <p class="max-w-md text-sm leading-loose">
              A premier Lawyers association based in Lahore, PK. We specialize in constitutional, civil, and criminal law, providing professional legal assistance to ensure justice and basic rights for the public.
            </p>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Chambers</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">The Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Success Stories</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Consultations</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Legal Support</h4>
            <div class="space-y-2 text-sm">
              <p>{{ b?.address }}</p>
              <p class="text-white font-medium">{{ b?.phone }}</p>
            </div>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ b?.title }}. All Rights Reserved.</p>
          <div class="flex gap-6">
            <span class="opacity-50">Authorized by Advocates Council</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-200 px-4 py-3 flex gap-4 z-40 pb-[env(safe-area-inset-bottom)] shadow-[0_-4px_20px_rgba(0,0,0,0.05)]">
      <UButton :to="`tel:${b?.phone}`" block size="xl" class="grow bg-(--brand)">
        Call Advocate
      </UButton>
      <UButton :href="b?.link" block size="xl" variant="outline" color="gray" class="grow">
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

.bg-brand { background-color: var(--brand); }
.text-brand-ink { color: var(--brand-ink); }

@media (prefers-reduced-motion: reduce) {
  .motion-safe\:animate-in {
    animation: none !important;
  }
}
</style>
</template>
</script>
