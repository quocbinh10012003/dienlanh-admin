<template>
  <div class="p-6 max-w-xl mx-auto">
    <h1 class="text-2xl font-bold mb-4">Sửa Tin Tức</h1>

    <form v-if="loaded" @submit.prevent="submitForm" class="space-y-4">
      <input
        v-model="title"
        type="text"
        placeholder="Tiêu đề"
        class="w-full border border-gray-300 px-4 py-2 rounded"
        required
      />
      <input
        v-model="subtitle"
        type="text"
        placeholder="Phụ đề"
        class="w-full border border-gray-300 px-4 py-2 rounded"
        required
      />
      <textarea
        v-model="description"
        placeholder="Mô tả"
        class="w-full border border-gray-300 px-4 py-2 rounded h-32"
        required
      ></textarea>

      <!-- ảnh hiện tại -->
      <div v-if="img" class="space-y-2">
        <p class="font-semibold">Ảnh hiện tại:</p>
        <img
          :src="`http://localhost:3000${img}`"
          alt="news-img"
          class="h-32 rounded object-cover"
        />
      </div>

      <!-- upload ảnh mới -->
      <div>
        <p class="font-semibold">Đổi ảnh (tùy chọn):</p>
        <input type="file" @change="onFileChange" />
      </div>

      <button
        type="submit"
        class="bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700"
      >
        Cập nhật
      </button>
    </form>

    <p v-else class="text-gray-500">Đang tải dữ liệu...</p>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  middleware: ['auth'],
});

import { ref, onMounted } from 'vue';
import { useRoute, useRouter } from 'vue-router';

interface News {
  id: number;
  title: string;
  subtitle: string;
  description: string;
  img?: string;
}

const route = useRoute();
const router = useRouter();

const id = route.params.id as string;

const title = ref('');
const subtitle = ref('');
const description = ref('');
const img = ref<string | null>(null);
const file = ref<File | null>(null);
const loaded = ref(false);

onMounted(async () => {
  try {
    const news = await $fetch<News>(`http://localhost:3000/news/${id}`);
    title.value = news.title;
    subtitle.value = news.subtitle;
    description.value = news.description;
    img.value = news.img || null;
    loaded.value = true;
  } catch (err) {
    alert('Không tìm thấy tin tức!');
    router.push('/news');
  }
});

const onFileChange = (e: Event) => {
  const target = e.target as HTMLInputElement;
  if (target.files && target.files[0]) {
    file.value = target.files[0];
  }
};

const submitForm = async () => {
  try {
    const formData = new FormData();
    formData.append('title', title.value);
    formData.append('subtitle', subtitle.value);
    formData.append('description', description.value);
    if (file.value) {
      formData.append('file', file.value);
    }

    await $fetch(`http://localhost:3000/news/${id}`, {
      method: 'PUT',
      body: formData,
    });

    router.push('/news');
  } catch (err) {
    alert('Lỗi khi cập nhật tin tức');
    console.error(err);
  }
};
</script>
