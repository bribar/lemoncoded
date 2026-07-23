<template>
    <main class="min-h-screen overflow-hidden bg-[#fffdf4] text-[#262626]">

        <section class="relative px-6 py-10 lg:px-8">
            <Navbar />
        </section>

        <router-view />

        <Footer />

    </main>
</template>

<script setup>
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'
</script>
