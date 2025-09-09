<template>
  <div class="p-6 max-w-xl mx-auto">
    <h1 class="text-2xl font-bold mb-4">Thêm Tin Tức</h1>

    <form @submit.prevent="submitForm" class="space-y-4">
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

      <!-- Upload file -->
      <input
        type="file"
        accept="image/*"
        @change="handleFileUpload"
        class="w-full border border-gray-300 px-4 py-2 rounded"
      />

      <!-- Preview ảnh -->
      <div v-if="previewUrl" class="mt-2">
        <img :src="previewUrl" alt="preview" class="max-h-48 rounded shadow" />
      </div>

      <button
        type="submit"
        class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
      >
        Thêm
      </button>
    </form>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  middleware: ['auth'],
});

import { ref } from 'vue';
import { useRouter } from 'vue-router';

const title = ref('');
const subtitle = ref('');
const description = ref('');
const file = ref<File | null>(null);
const previewUrl = ref<string | null>(null);

const router = useRouter();

const handleFileUpload = (e: Event) => {
  const target = e.target as HTMLInputElement;
  if (target.files && target.files[0]) {
    file.value = target.files[0];
    previewUrl.value = URL.createObjectURL(target.files[0]);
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

    await $fetch('http://localhost:3000/news', {
      method: 'POST',
      body: formData,
    });

    router.push('/news');
  } catch (err) {
    alert('Lỗi khi thêm tin tức');
    console.error(err);
  }
};
</script>
