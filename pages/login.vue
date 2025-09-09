<template>
  <div class="min-h-screen flex items-center justify-center bg-gray-100 pb-50">
    

    <div class="w-full max-w-md p-6 bg-white rounded shadow">
      <h1 class="text-2xl font-semibold text-center mb-6">Đăng nhập Admin</h1>

      <form @submit.prevent="handleLogin" class="space-y-4">
        <div>
          <label for="username" class="block text-sm font-medium">Tên đăng nhập</label>
          <input
            id="username"
            v-model="username"
            type="text"
            class="w-full px-4 py-2 border rounded focus:outline-none focus:ring focus:border-blue-400"
            required
          />
        </div>

        <div>
          <label for="password" class="block text-sm font-medium">Mật khẩu</label>
          <input
            id="password"
            v-model="password"
            type="password"
            class="w-full px-4 py-2 border rounded focus:outline-none focus:ring focus:border-blue-400"
            required
          />
        </div>

        <div v-if="errorMessage" class="text-red-500 text-sm">
          {{ errorMessage }}
        </div>

        <button
          type="submit"
          class="w-full bg-blue-600 text-white py-2 px-4 rounded hover:bg-blue-700 transition"
        >
          Đăng nhập
        </button>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useRuntimeConfig, useCookie } from '#app'

const username = ref('')
const password = ref('')
const errorMessage = ref('')
const router = useRouter()
const config = useRuntimeConfig()

interface LoginResponse {
  access_token: string
}

const handleLogin = async () => {
  try {
    const response = await $fetch<LoginResponse>(`${config.public.apiBase}/auth/login`, {
      method: 'POST',
      body: { username: username.value, password: password.value },
    })

    const token = useCookie('token')
    token.value = response.access_token

    errorMessage.value = ''
    await router.push('/') // hoặc '/admin' nếu đó là trang dashboard
  } catch (error) {
    errorMessage.value = 'Sai tài khoản hoặc mật khẩu.'
  }
}
</script>
