<template>
  <div class="p-6">
    <div class="flex justify-between items-center mb-4">
      <h1 class="text-2xl font-bold">Quản lý Sản phẩm</h1>
      <NuxtLink
        to="/products/create"
        class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700"
      >
        + Thêm sản phẩm
      </NuxtLink>
    </div>

    <table class="w-full border border-gray-300 text-sm">
      <thead class="bg-gray-100">
        <tr>
          <th class="border px-4 py-2">ID</th>
          <th class="border px-4 py-2">Ảnh</th>
          <th class="border px-4 py-2">Tên</th>
          <th class="border px-4 py-2">Giá</th>
          <th class="border px-4 py-2">Mô tả</th>
          <th class="border px-4 py-2">Thao tác</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="product in products" :key="product.id">
          <td class="border px-4 py-2 text-center">{{ product.id }}</td>
          <!-- 👇 ảnh nhỏ hiển thị -->
          <td class="border px-4 py-2 text-center">
            <img
              v-if="product.img"
              :src="`http://localhost:3000/${product.img}`"
              alt="Ảnh sản phẩm"
              class="w-16 h-16 object-cover mx-auto rounded"
            />
            <span v-else class="text-gray-400 italic">Không có ảnh</span>
          </td>
          <td class="border px-4 py-2">{{ product.name }}</td>
          <td class="border px-4 py-2">{{ product.price }}</td>
          <td class="border px-4 py-2">{{ product.description }}</td>
          <td class="border px-4 py-2 text-center space-x-2">
            <NuxtLink
              :to="`/products/edit/${product.id}`"
              class="text-blue-600 hover:underline"
            >
              Sửa
            </NuxtLink>
            <button
              @click="deleteProduct(product.id)"
              class="text-red-600 hover:underline"
            >
              Xoá
            </button>
          </td>
        </tr>
      </tbody>
    </table>

    <p
      v-if="products.length === 0"
      class="mt-4 text-gray-500 text-center"
    >
      Không có sản phẩm nào.
    </p>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  middleware: ['auth']
});

import { ref, onMounted } from 'vue';

interface Product {
  id: number;
  name: string;
  price: string;
  description: string;
  img?: string; // 👈 thêm field img
}

const products = ref<Product[]>([]);

const fetchProducts = async () => {
  try {
    const res = await $fetch<Product[]>('http://localhost:3000/products');
    products.value = res;
  } catch (error) {
    console.error('Lỗi khi tải sản phẩm:', error);
  }
};

const deleteProduct = async (id: number) => {
  if (confirm('Bạn có chắc muốn xoá sản phẩm này?')) {
    try {
      await $fetch(`http://localhost:3000/products/${id}`, {
        method: 'DELETE'
      });
      products.value = products.value.filter((p) => p.id !== id);
    } catch (error) {
      alert('Xoá thất bại. Vui lòng thử lại.');
    }
  }
};

onMounted(fetchProducts);
</script>
