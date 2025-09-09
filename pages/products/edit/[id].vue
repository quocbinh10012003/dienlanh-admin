<template>
  <div class="p-6 max-w-xl mx-auto">
    <h2 class="text-xl font-bold mb-4">Chỉnh sửa sản phẩm</h2>

    <form v-if="form" @submit.prevent="handleSubmit" class="space-y-4">
      <input
        v-model="form.name"
        type="text"
        placeholder="Tên sản phẩm"
        class="w-full border p-2 rounded"
        required
      />
      <input
        v-model="form.price"
        type="number"
        placeholder="Giá"
        class="w-full border p-2 rounded"
        required
      />
      <textarea
        v-model="form.description"
        placeholder="Mô tả"
        class="w-full border p-2 rounded"
        required
      ></textarea>

      <!-- Ảnh hiện tại -->
      <div v-if="form.img" class="mt-2">
        <p class="text-sm text-gray-600 mb-1">Ảnh hiện tại:</p>
        <img
          :src="`http://localhost:3000/${form.img}`"
          alt="Ảnh sản phẩm"
          class="w-32 h-32 object-cover rounded border"
        />
      </div>

      <!-- Upload ảnh mới -->
      <input
        type="file"
        @change="handleFileChange"
        class="w-full border p-2 rounded"
        accept="image/*"
      />

      <button
        type="submit"
        class="bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700"
      >
        Cập nhật
      </button>
    </form>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  middleware: ['auth']
});

import { ref, onMounted } from 'vue';
import { useRoute, useRouter } from 'vue-router';

interface Product {
  id: number;
  name: string;
  price: number;
  description: string;
  img?: string;
}

const route = useRoute();
const router = useRouter();

const form = ref<Product | null>(null);
const selectedFile = ref<File | null>(null);

const fetchProduct = async () => {
  try {
    const data = await $fetch<Product>(
      `http://localhost:3000/products/${route.params.id}`
    );
    form.value = data;
  } catch (error) {
    alert('Không tìm thấy sản phẩm');
    console.error(error);
  }
};

const handleFileChange = (e: Event) => {
  const target = e.target as HTMLInputElement;
  if (target.files && target.files.length > 0) {
    selectedFile.value = target.files[0];
  }
};
const handleSubmit = async () => {
  if (!form.value) return;

  try {
    const formData = new FormData();
    formData.append('name', form.value.name);
    formData.append('price', String(form.value.price));
    formData.append('description', form.value.description);
    formData.append('category', (form.value as any).category ?? ''); // 👈 bắt buộc vì entity require

    if (selectedFile.value) {
      formData.append('file', selectedFile.value);
    }

    const res = await fetch(`http://localhost:3000/products/${route.params.id}`, {
      method: 'PUT',
      body: formData
    });

    if (!res.ok) {
      const errText = await res.text();
      console.error("❌ Server raw response:", errText);
      throw new Error(errText);
    }

    router.push('/products');
  } catch (error: any) {
    console.error("❌ Update failed:", error);
    alert(`Cập nhật thất bại: ${error.message}`);
  }
};



onMounted(fetchProduct);
</script>
