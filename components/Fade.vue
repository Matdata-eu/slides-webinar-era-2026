<script setup lang="ts">
// Screenshots that cross-fade from one to the next while the slide is shown, each with its own caption.
// Exports (PDF/PNG) show the first one.
import { onUnmounted, ref, watch } from 'vue'
import { useIsSlideActive, useNav } from '@slidev/client'
const props = withDefaults(defineProps<{ shots: { src: string, caption: string }[], every?: number, fit?: string }>(), { every: 3500, fit: 'cover' })
const asset = (p?: string) => (p && p.startsWith('/') ? import.meta.env.BASE_URL + p.slice(1) : p)
const { isPrintMode } = useNav()
const isActive = useIsSlideActive()
const at = ref(0)
let timer: ReturnType<typeof setInterval> | undefined
watch(isActive, (active) => {
  if (timer) clearInterval(timer)
  at.value = 0
  if (active && !isPrintMode.value) timer = setInterval(() => { at.value = (at.value + 1) % props.shots.length }, props.every)
}, { immediate: true })
onUnmounted(() => { if (timer) clearInterval(timer) })
</script>

<template>
  <div class="fade">
    <div class="frame">
      <img v-for="(s, i) in shots" :key="s.src" :src="asset(s.src)" :alt="s.caption" :class="{ on: i === at }" :style="{ objectFit: fit }" />
    </div>
    <div class="bar">
      <span class="cap">{{ shots[at].caption }}</span>
      <span class="dots"><i v-for="(s, i) in shots" :key="s.src" :class="{ on: i === at }" /></span>
    </div>
  </div>
</template>

<style scoped>
.frame { position: relative; width: 100%; aspect-ratio: 16 / 10; border-radius: 10px; overflow: hidden; border: 1px solid var(--c-stroke); box-shadow: 0 10px 30px rgba(0, 0, 0, .35); background: #0F1830; }
.frame img { position: absolute; inset: 0; width: 100%; height: 100%; object-position: top left; opacity: 0; transition: opacity .9s ease; }
.frame img.on { opacity: 1; }
.bar { display: flex; justify-content: space-between; align-items: center; margin-top: 6px; }
.cap { font-size: 12.5px; color: #fff; background: rgba(30, 40, 105, .92); padding: 3px 10px; border-radius: 6px; border-left: 4px solid var(--c-sky); }
.dots { display: flex; gap: 5px; }
.dots i { width: 7px; height: 7px; border-radius: 50%; background: var(--c-stroke); transition: background .4s; }
.dots i.on { background: var(--c-sky); }
</style>
