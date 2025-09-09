<template>
  <div class="p-8 max-w-3xl mx-auto">
    <h1 class="text-3xl font-bold text-gray-800 mb-6">🎉 Chào mừng đến với Trang Quản trị</h1>

    <ul class="space-y-4">
      <li>
        <NuxtLink
          to="/products"
          class="block bg-blue-600 text-white px-6 py-3 rounded shadow hover:bg-blue-700 transition"
        >
          🛍️ Quản lý Sản phẩm
        </NuxtLink>
      </li>
      <li>
        <NuxtLink
          to="/news"
          class="block bg-green-600 text-white px-6 py-3 rounded shadow hover:bg-green-700 transition"
        >
          📰 Quản lý Tin tức
        </NuxtLink>
      </li>
      <li>
        <NuxtLink
          to="/contacts"
          class="block bg-purple-600 text-white px-6 py-3 rounded shadow hover:bg-purple-700 transition"
        >
          📩 Xem Liên hệ
        </NuxtLink>
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import { useRouter } from 'vue-router'

const token = useCookie('token')
const router = useRouter()

onMounted(() => {
  if (!token.value) {
    router.push('/login')
  }
})
</script>
