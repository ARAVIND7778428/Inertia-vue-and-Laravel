<script setup>
import { Link } from '@inertiajs/vue3';
import AppLayout from '@/Layouts/AppLayout.vue';

const props = defineProps({
    post: Object,
});
</script>

<template>
    <AppLayout>
        <div class="max-w-3xl mx-auto bg-white p-6 md:p-8 rounded-lg shadow-md">
            <div class="flex justify-between items-start mb-6 pb-6 border-b border-gray-200">
                <div>
                    <h1 class="text-3xl font-bold text-gray-900 mb-2">{{ post.title }}</h1>
                    <div class="flex items-center space-x-4 text-sm text-gray-500">
                        <span>{{ post.slug }}</span>
                        <span :class="post.status === 'publish' ? 'bg-green-100 text-green-800' : 'bg-gray-100 text-gray-800'"
                            class="px-2 py-0.5 text-xs font-semibold rounded-full">
                            {{ post.status.charAt(0).toUpperCase() + post.status.slice(1) }}
                        </span>
                    </div>
                </div>
                <div class="flex space-x-3">
                    <Link href="/posts" class="text-sm font-medium text-gray-600 hover:text-gray-900 bg-gray-100 hover:bg-gray-200 px-4 py-2 rounded-md transition shadow-sm border border-gray-200">Back</Link>
                    <Link :href="`/posts/${post.id}/edit`" class="text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 px-4 py-2 rounded-md shadow-sm transition">Edit Post</Link>
                </div>
            </div>

            <div class="prose max-w-none text-gray-800 leading-relaxed whitespace-pre-wrap">{{ post.content }}</div>

            <div class="mt-10 pt-6 border-t border-gray-100 text-sm text-gray-500">
                <span>Posted: {{ new Date(post.created_at).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' }) }}</span>
            </div>
        </div>
    </AppLayout>
</template>