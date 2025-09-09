<!-- layouts/default.vue -->
<template>
    <div class="flex flex-col min-h-screen">
        <Header />

        <main class="flex-1 container mx-auto px-4 pt-24 pb-6">

            <slot />
        </main>

        <Footer />
    </div>
</template>


<script setup lang="ts">

import Header from '~/components/Header.vue'
import Footer from '~/components/Footer.vue'

</script>
