<template>
    <div class="min-h-screen flex">
        <aside class="w-64 bg-gray-800 text-white p-4">
            <h2 class="text-xl font-bold mb-4">Admin Panel</h2>
            <ul class="space-y-2">
                <li>
                    <NuxtLink to="/admin">Dashboard</NuxtLink>
                </li>
                <li>
                    <NuxtLink to="/admin/products">Sản phẩm</NuxtLink>
                </li>
                <li>
                    <NuxtLink to="/admin/news">Tin tức</NuxtLink>
                </li>
                <li>
                    <NuxtLink to="/admin/contacts">Liên hệ</NuxtLink>
                </li>
            </ul>
        </aside>
        <main class="flex-1 p-6 bg-gray-50">
            <slot />
        </main>
    </div>
</template>
