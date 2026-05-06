<script setup>
import { Link, usePage } from '@inertiajs/vue3';
import { computed } from 'vue';

const flash = computed(() => usePage().props.flash);
</script>

<template>
    <div class="min-h-screen bg-gray-100">
        <nav class="bg-white shadow-sm border-b border-gray-200">
            <div class="max-w-7xl mx-auto px-4 py-4 flex justify-between items-center">
                <Link href="/posts" class="text-xl font-bold text-gray-900">Blog</Link>
            </div>
        </nav>

        <main class="max-w-7xl mx-auto py-8 px-4">
            <div v-if="flash?.success" class="bg-green-100 border border-green-400 text-green-700 px-4 py-3 rounded mb-6">
                {{ flash.success }}
            </div>

            <slot />
        </main>
    </div>
</template>
