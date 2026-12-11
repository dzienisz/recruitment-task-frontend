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

    <p v-else-if="comments.length === 0" class="text-gray-500 m-0">
      Brak komentarzy do tego zdjęcia. Bądź pierwszy!
    </p>

    <ul v-else class="list-none m-0 p-0 flex flex-col gap-6">
      <li v-for="comment in comments" :key="comment.id">
        <div class="flex items-center gap-3 mb-2">
          <img :src="comment.avatar" alt="" class="w-10 h-10 rounded-full object-cover" />
          <div>
            <p class="text-sm font-semibold m-0">{{ comment.author }}</p>
            <p class="text-xs text-gray-500 m-0">{{ comment.createdAt }}</p>
          </div>
        </div>
        <p class="text-gray-700 m-0">{{ comment.content }}</p>
      </li>
    </ul>
  </section>
</template>
