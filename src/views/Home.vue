<!-- src/views/Home.vue -->
<template>
  
    <!-- Hero -->
    <section class="relative px-6 py-10 lg:px-8">
      <div class="absolute -right-24 top-20 h-72 w-72 rounded-full bg-[#ec4fb0]/20 blur-3xl"></div>
      <div class="absolute -left-24 bottom-10 h-72 w-72 rounded-full bg-[#faff00]/30 blur-3xl"></div>

      <div class="mx-auto grid max-w-7xl items-center gap-12 py-12 lg:grid-cols-2">
        <div>
          <p class="mb-5 inline-flex rounded-full bg-[#faff00] px-4 py-2 text-sm font-black uppercase tracking-wide">
            Web Design & Development
          </p>

          <h1 class="max-w-3xl text-5xl font-black leading-18 tracking-tight md:text-7xl">
            Fresh websites,
            <span class="text-[#ec4fb0]">squeezed</span>
            to perfection.
          </h1>

          <p class="mt-6 max-w-xl text-lg leading-8 text-neutral-600">
            Lemon Coded builds bright, modern, easy-to-use websites for brands,
            businesses, churches, and creatives who want to stand out online.
          </p>

          <div class="mt-10 flex flex-col gap-4 sm:flex-row">
            <a
              href="#contact"
              class="rounded-full bg-[#262626] px-8 py-4 text-center font-bold text-white transition hover:-translate-y-1 hover:bg-[#ec4fb0]"
            >
              Start a Project
            </a>

            <a
              href="#services"
              class="rounded-full border-2 border-[#262626] px-8 py-4 text-center font-bold transition hover:-translate-y-1 hover:bg-[#faff00]"
            >
              See Services
            </a>
          </div>
        </div>

        <div class="relative">
          <div class="absolute inset-0 rotate-6 rounded-[3rem] bg-[#faff00]"></div>
          <div class="relative rounded-[3rem] bg-[#ec4fb0] p-8 shadow-2xl">
            <div class="rounded-[2rem] bg-white/95 p-8">
              <img src="@/assets/LemonCoded-OnWhite.png" alt="Lemon Coded" class="mx-auto w-48" />

              <div class="mt-8 grid grid-cols-2 gap-4">
                <div class="rounded-2xl bg-[#fff7cc] p-5">
                  <p class="text-4xl font-black">1</p>
                  <p class="mt-2 font-bold">Design</p>
                </div>
                <div class="rounded-2xl bg-[#ffe1f3] p-5">
                  <p class="text-4xl font-black">2</p>
                  <p class="mt-2 font-bold">Develop</p>
                </div>
                <div class="rounded-2xl bg-[#ffe1f3] p-5">
                  <p class="text-4xl font-black">3</p>
                  <p class="mt-2 font-bold">Launch</p>
                </div>
                <div class="rounded-2xl bg-[#fff7cc] p-5">
                  <p class="text-4xl font-black">4</p>
                  <p class="mt-2 font-bold">Grow</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services -->
    <section id="services" class="px-6 py-24 lg:px-8">
      <div class="mx-auto max-w-7xl">
        <div class="max-w-2xl">
          <p class="font-black uppercase tracking-wide text-[#ec4fb0]">What we do</p>
          <h2 class="mt-3 text-4xl font-black md:text-5xl">
            Sweet sites without the sticky mess.
          </h2>
        </div>

        <div class="mt-12 grid gap-6 md:grid-cols-2 lg:grid-cols-4">
          <div v-for="service in services" :key="service.title" class="rounded-3xl bg-white p-8 shadow-sm ring-1 ring-black/5 transition hover:-translate-y-1 hover:shadow-xl">
            <div class="mb-6 flex h-14 w-14 items-center justify-center rounded-2xl bg-[#fff7cc] text-2xl">
              {{ service.icon }}
            </div>
            <h3 class="text-xl font-black">{{ service.title }}</h3>
            <p class="mt-4 leading-7 text-neutral-600">{{ service.text }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section id="contact" class="px-6 py-24 lg:px-8">
      <div class="mx-auto max-w-5xl rounded-[3rem] bg-[#262626] px-8 py-16 text-center text-white md:px-16">
        <p class="text-sm font-black uppercase tracking-widest text-[#faff00]">
          Ready for something fresh?
        </p>
        <h2 class="mt-4 text-4xl font-black md:text-6xl">
          Let’s make your website pop.
        </h2>
        <p class="mx-auto mt-6 max-w-2xl text-lg leading-8 text-white/70">
          Whether you need a clean business site, a playful brand refresh, or a custom-built web experience,
          Lemon Coded can help bring it to life.
        </p>

        <a
          href="mailto:hello@lemoncoded.com"
          class="mt-10 inline-flex rounded-full bg-[#faff00] px-8 py-4 font-black text-[#262626] transition hover:-translate-y-1 hover:bg-white"
        >
          hello@lemoncoded.com
        </a>
      </div>
    </section>
  
</template>

<script setup lang="ts">
const services = [
  {
    icon: '🍋',
    title: 'Web Design',
    text: 'Clean, memorable website designs that feel custom, polished, and true to your brand.',
  },
  {
    icon: '💻',
    title: 'Development',
    text: 'Fast, responsive websites built with modern tools like Vue, Tailwind, and clean code.',
  },
  {
    icon: '🧃',
    title: 'WordPress',
    text: 'Custom WordPress sites that are easier to manage and don’t feel like basic templates.',
  },
  {
    icon: '✨',
    title: 'Care Plans',
    text: 'Ongoing updates, fixes, support, and improvements so your site stays fresh.',
  },
]
</script>