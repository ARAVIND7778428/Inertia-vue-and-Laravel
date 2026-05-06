<script setup>
import { Link, router } from '@inertiajs/vue3';
import AppLayout from '@/Layouts/AppLayout.vue';

const props = defineProps({
    posts: Object,
});

function destroy(id) {
    if (confirm('Are you sure you want to delete this post?')) {
        router.delete(`/posts/${id}`);
    }
}

</script>

<template>
    <AppLayout>
        <div class="bg-white p-6 md:p-8 rounded-lg shadow-md">
            <div class="flex justify-between items-center mb-6">
                <h1 class="text-3xl font-bold text-gray-900">Manage Posts</h1>
                <Link href="/posts/create" class="bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2 px-4 rounded-md transition duration-200 shadow-sm">
                    Create New Post
                </Link>
            </div>

            <div class="overflow-x-auto">
                <table class="min-w-full bg-white border border-gray-200 shadow-sm rounded-lg overflow-hidden">
                    <thead class="bg-gray-50 border-b border-gray-200">
                        <tr>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider w-16">No</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Title</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Slug</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Status</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Actions</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-gray-200">
                        <tr v-for="(post, index) in posts.data" :key="post.id" class="hover:bg-gray-50 transition duration-150">
                            <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500 text-center">{{ posts.from + index }}</td>
                            <td class="px-6 py-4 text-sm font-medium text-gray-900">{{ post.title }}</td>
                            <td class="px-6 py-4 text-sm text-gray-500">{{ post.slug }}</td>
                            <td class="px-6 py-4 whitespace-nowrap text-sm">
                                <span :class="post.status === 'publish' ? 'bg-green-100 text-green-800' : 'bg-gray-100 text-gray-800'"
                                    class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full">
                                    {{ post.status.charAt(0).toUpperCase() + post.status.slice(1) }}
                                </span>
                            </td>
                            <td class="px-6 py-4 whitespace-nowrap text-sm font-medium space-x-2">
                                <Link :href="`/posts/${post.id}`" class="inline-flex items-center px-3 py-1.5 bg-blue-600 rounded-md text-xs text-white uppercase hover:bg-blue-700 transition shadow-sm">View</Link>
                                <Link :href="`/posts/${post.id}/edit`" class="inline-flex items-center px-3 py-1.5 bg-amber-500 rounded-md text-xs text-white uppercase hover:bg-amber-600 transition shadow-sm">Edit</Link>
                                <button @click="destroy(post.id)" class="inline-flex items-center px-3 py-1.5 bg-red-600 rounded-md text-xs text-white uppercase hover:bg-red-700 transition shadow-sm">Delete</button>
                            </td>
                        </tr>
                        <tr v-if="!posts?.data || posts.data.length === 0">
                            <td colspan="5" class="px-6 py-4 text-center text-sm text-gray-500">
                                No posts found.
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <!-- Pagination -->
            <div v-if="posts?.links?.length > 3" class="mt-6 flex justify-center space-x-1">
                <template v-for="link in posts.links" :key="link.label">
                    <Link v-if="link.url" :href="link.url"
                        class="px-3 py-1 rounded text-sm"
                        :class="link.active ? 'bg-blue-600 text-white' : 'bg-white text-gray-700 hover:bg-gray-100 border border-gray-300'"
                        v-html="link.label" />
                    <span v-else class="px-3 py-1 rounded text-sm text-gray-400" v-html="link.label" />
                </template>
            </div>
        </div>
    </AppLayout>
</template>