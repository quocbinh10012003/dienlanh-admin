<template>
  <div class="p-6 max-w-xl mx-auto">
    <h2 class="text-xl font-bold mb-4">Thêm sản phẩm</h2>

    <form @submit.prevent="handleSubmit" class="space-y-4">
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

      <!-- 👇 input upload ảnh -->
      <input
        type="file"
        accept="image/*"
        @change="handleFileChange"
        class="w-full border p-2 rounded"
      />

      <button
        type="submit"
        class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
      >
        Lưu
      </button>
    </form>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  middleware: ['auth']
});
import { ref } from 'vue';
import { useRouter } from 'vue-router';

const router = useRouter();

const form = ref({
  name: '',
  price: '',
  description: ''
});
const file = ref<File | null>(null);

const handleFileChange = (e: Event) => {
  const target = e.target as HTMLInputElement;
  if (target.files && target.files.length > 0) {
    file.value = target.files[0];
  }
};

const handleSubmit = async () => {
  try {
    const formData = new FormData();
    formData.append('name', form.value.name);
    formData.append('price', form.value.price);
    formData.append('description', form.value.description);
    if (file.value) {
      formData.append('file', file.value); // 👈 trùng tên với FileInterceptor('file') bên BE
    }   

    await $fetch('http://localhost:3000/products', {
      method: 'POST',
      body: formData
    });

    router.push('/products');
  } catch (error) {
    alert('Thêm thất bại!');
    console.error(error);
  }
};
</script>
