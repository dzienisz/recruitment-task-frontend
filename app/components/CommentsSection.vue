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

const { data, status, refresh } = await useFetch<Comment[]>('/api/comments.json', { server: false })

const comments = computed(() => {
  return data.value?.filter((comment) => comment.photoId === props.photoId) ?? []
})

const isLoading = computed(() => status.value === 'idle' || status.value === 'pending')
</script>

<template>
  <section class="bg-white border border-gray-200 rounded-xl p-6 shadow-sm">
    <h2 class="text-lg font-semibold m-0 mb-4">Komentarze <span v-if="status === 'success'">({{ comments.length }})</span></h2>
    <div v-if="isLoading">Ładowanie komentarzy…</div>

    <div v-else-if="status === 'error'" role="alert" class="flex flex-col items-start gap-2 text-red-700">
      <p class="m-0">Nie udało się pobrać komentarzy.</p>
      <button
        type="button"
        class="px-3.5 py-1.5 rounded-lg border border-gray-200 bg-white hover:bg-gray-100 hover:border-blue-600 transition focus:outline-none focus-visible:ring-4 focus-visible:ring-blue-500/40"
        @click="refresh()"
      >
        Spróbuj ponownie
      </button>
    </div>
  </section>
</template>
