<script setup lang="ts">
// A looping, muted background video behind a slide. Exports (PDF/PNG) skip it, so the slide's still background shows.
import { useNav } from '@slidev/client'
defineProps<{ src: string, poster?: string }>()
const asset = (p?: string) => (p && p.startsWith('/') ? import.meta.env.BASE_URL + p.slice(1) : p)
const { isPrintMode } = useNav()
</script>

<template>
  <video v-if="!isPrintMode" class="tt-video" :src="asset(src)" :poster="asset(poster)" autoplay loop muted playsinline />
</template>
