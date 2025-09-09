<template>
  <header class="bg-blue-600 text-white p-4 shadow fixed top-0 left-0 right-0 z-50">
    <div class="container mx-auto flex items-center justify-between">
      <!-- Logo về trang chủ -->
      <NuxtLink to="/" class="text-xl font-bold hover:underline">Admin Dashboard</NuxtLink>

      <!-- Navigation center -->
      <nav class="flex-1 flex justify-center space-x-6">
        <NuxtLink to="/" class="hover:underline">Trang chủ</NuxtLink>
        <NuxtLink to="/products" class="hover:underline">Sản phẩm</NuxtLink>
        <NuxtLink to="/news" class="hover:underline">Tin tức</NuxtLink>
        <NuxtLink to="/contacts" class="hover:underline">Liên hệ</NuxtLink>
      </nav>

      <!-- Logout button -->
      <button
        @click="logout"
        class="bg-red-500 hover:bg-red-600 text-white px-3 py-1 rounded text-sm transition"
      >
        Đăng xuất
      </button>
    </div>
  </header>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router'
const router = useRouter()

const logout = () => {
  const token = useCookie('token')
  token.value = null
  router.push('/login')
}
</script>
