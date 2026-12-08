<script setup lang="ts">
interface Comment {
  id: string
  photoId: string
  author: string
  avatar: string
  content: string
  createdAt: string
}

const props = defineProps<{
  photoId: string
}>()

const { data, pending } = await useFetch<Comment[]>('/api/comments.json', { server: false })

const comments = computed(() => {
  return data.value?.filter((comment) => comment.photoId === props.photoId) ?? []
})
</script>

<template>
  <section class="bg-white border border-gray-200 rounded-xl p-6 shadow-sm">
    <h2 class="text-lg font-semibold m-0 mb-4">Komentarze ({{ comments.length }})</h2>
    <div v-if="pending">Ładowanie komentarzy...</div>
  </section>
</template>
