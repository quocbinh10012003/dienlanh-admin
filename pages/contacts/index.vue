<template>
    <div class="p-6">
        <h1 class="text-2xl font-bold mb-4">Danh sách Liên hệ</h1>

        <table class="w-full border border-gray-300 text-sm">
            <thead class="bg-gray-100">
                <tr>
                    <th class="border px-4 py-2">ID</th>
                    <th class="border px-4 py-2">Họ tên</th>
                    <th class="border px-4 py-2">SDT</th>
                    <th class="border px-4 py-2">Nội dung</th>
                    <th class="border px-4 py-2">Ngày gửi</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="contact in contacts" :key="contact.id">
                    <td class="border px-4 py-2 text-center">{{ contact.id }}</td>
                    <td class="border px-4 py-2">{{ contact.name }}</td>
                    <td class="border px-4 py-2">{{ contact.phone }}</td>
                    <td class="border px-4 py-2">{{ contact.description }}</td>
                    <td class="border px-4 py-2">{{ contact.create_at }}</td>
                </tr>
            </tbody>
        </table>
    </div>
</template>

<script setup lang="ts">
definePageMeta({
  middleware: ['auth']
})
import { ref, onMounted } from 'vue'

interface Contact {
    id: number
    name: string
    phone: string
    description: string
    create_at: string
}

const contacts = ref<Contact[]>([])

const fetchContacts = async () => {
    try {
        const res = await $fetch<Contact[]>('http://localhost:3000/contacts', {
  credentials: 'include' // 👈 Gửi cookie chứa token đi
})

        contacts.value = res
    } catch (err) {
        console.error('Lỗi khi tải liên hệ:', err)
    }
}

onMounted(fetchContacts)
</script>
