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

const { data, status } = await useFetch<Comment[]>('/api/comments.json', { server: false })

const comments = computed(() => {
  return data.value?.filter((comment) => comment.photoId === props.photoId) ?? []
})

const isLoading = computed(() => status.value === 'idle' || status.value === 'pending')
</script>

<template>
  <section class="bg-white border border-gray-200 rounded-xl p-6 shadow-sm">
    <h2 class="text-lg font-semibold m-0 mb-4">Komentarze <span v-if="!isLoading">({{ comments.length }})</span></h2>
    <div v-if="isLoading">Ładowanie komentarzy…</div>
  </section>
</template>
