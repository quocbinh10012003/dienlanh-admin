<template>
  <div class="p-6">
    <div class="flex justify-between items-center mb-4">
      <h1 class="text-2xl font-bold">Quản lý Tin tức</h1>
      <NuxtLink
        to="/news/create"
        class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
      >
        + Thêm tin
      </NuxtLink>
    </div>

    <table class="w-full border border-gray-300 text-sm">
      <thead class="bg-gray-100">
        <tr>
          <th class="border px-4 py-2">ID</th>
          <th class="border px-4 py-2">Ảnh</th>
          <th class="border px-4 py-2">Tiêu đề</th>
          <th class="border px-4 py-2">Mô tả</th>
          <th class="border px-4 py-2">Thao tác</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in news" :key="item.id">
          <td class="border px-4 py-2 text-center">{{ item.id }}</td>
          <td class="border px-4 py-2 text-center">
            <img
              v-if="item.img"
              :src="`http://localhost:3000${item.img}`"
              alt="thumb"
              class="h-12 mx-auto object-cover rounded"
            />
            <span v-else class="text-gray-400">Không có ảnh</span>
          </td>
          <td class="border px-4 py-2">{{ item.title }}</td>
          <td class="border px-4 py-2 truncate max-w-xs">
            {{ item.description }}
          </td>
          <td class="border px-4 py-2 text-center space-x-2">
            <NuxtLink
              :to="`/news/edit/${item.id}`"
              class="text-blue-600 hover:underline"
              >Sửa</NuxtLink
            >
            <button
              @click="deleteNews(item.id)"
              class="text-red-600 hover:underline"
            >
              Xoá
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  middleware: ['auth'],
});

import { ref, onMounted } from 'vue';

interface News {
  id: number;
  title: string;
  description: string;
  img?: string;
}

const news = ref<News[]>([]);

const fetchNews = async () => {
  try {
    const res = await $fetch<News[]>('http://localhost:3000/news');
    news.value = res;
  } catch (err) {
    console.error('Lỗi khi tải tin tức:', err);
  }
};

const deleteNews = async (id: number) => {
  if (confirm('Xoá tin này?')) {
    try {
      await $fetch(`http://localhost:3000/news/${id}`, { method: 'DELETE' });
      news.value = news.value.filter((n) => n.id !== id);
    } catch (err) {
      alert('Không thể xoá tin tức');
      console.error(err);
    }
  }
};

onMounted(fetchNews);
</script>
