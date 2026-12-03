<script setup lang="ts">
/**
 * Contents of the value tour as a metro line out of the DIM hub: the line draws itself, the stops light up
 * one by one, and a train runs along it. Every stop is one of the demos that follow.
 */
import { onUnmounted, ref, watch } from 'vue'
import { useIsSlideActive, useNav } from '@slidev/client'

const stops = [
  { l: 'DIM portal', d: 'files and datasets', x: 165, y: 120 },
  { l: 'Entity pages', d: 'a web page per asset', x: 265, y: 220 },
  { l: 'Key figures', d: 'computed from the graph', x: 365, y: 120 },
  { l: 'Search builder', d: 'questions by clicking', x: 465, y: 220 },
  { l: 'DIM Atlas', d: 'the graph on a map', x: 565, y: 120 },
  { l: 'TPS mapping', d: 'linked to timetable planning', x: 665, y: 220 },
  { l: 'Validation portal', d: 'quality checks, every run', x: 765, y: 120 },
  { l: 'REST API', d: 'for software developers', x: 855, y: 220 },
]
const HUB = { x: 70, y: 170 }
const path = `M ${HUB.x} ${HUB.y} ` + stops.map(p => `L ${p.x} ${p.y}`).join(' ')
const tones = Array(8).fill('#004494')

const { isPrintMode } = useNav()
const isActive = useIsSlideActive()
const lit = ref(stops.length)
const timers: ReturnType<typeof setTimeout>[] = []
watch(isActive, (active) => {
  timers.splice(0).forEach(clearTimeout)
  if (!active || isPrintMode.value) { lit.value = stops.length; return }
  lit.value = 0
  stops.forEach((_, i) => timers.push(setTimeout(() => { lit.value = i + 1 }, 500 + i * 330)))
}, { immediate: true })
onUnmounted(() => timers.forEach(clearTimeout))
</script>

<template>
  <div class="vt">
    <svg viewBox="0 0 940 340" class="svg">
      <defs>
        <linearGradient id="vt-line" x1="0" x2="1">
          <stop offset="0" stop-color="#0E6BB8" />
          <stop offset=".55" stop-color="#004494" />
          <stop offset="1" stop-color="#004494" />
        </linearGradient>
      </defs>
      <path :d="path" class="bed" />
      <path id="vt-path" :d="path" class="line" :class="{ on: isActive && !isPrintMode, still: isPrintMode }" pathLength="100" />
      <circle v-if="!isPrintMode" r="7" class="runner">
        <animateMotion dur="7s" repeatCount="indefinite" begin="3s"><mpath href="#vt-path" /></animateMotion>
      </circle>

      <g class="hub">
        <circle :cx="HUB.x" :cy="HUB.y" r="40" class="hub-c" />
        <text :x="HUB.x" :y="HUB.y + 8" text-anchor="middle" class="hub-t">DIM</text>
        <text :x="HUB.x" :y="HUB.y + 58" text-anchor="middle" class="hub-s">Digital Infrastructure Model</text>
        <text :x="HUB.x" :y="HUB.y + 73" text-anchor="middle" class="hub-s2">knowledge graph</text>
      </g>

      <g v-for="(p, i) in stops" :key="p.l" class="stop" :class="{ on: i < lit }">
        <circle :cx="p.x" :cy="p.y" r="13" class="st" :stroke="tones[i]" />
        <text :x="p.x" :y="p.y + 4.5" text-anchor="middle" class="num" :fill="tones[i]">{{ i + 1 }}</text>
        <text :x="p.x" :y="p.y + (p.y < 170 ? -34 : 34)" text-anchor="middle" class="lab">{{ p.l }}</text>
        <text :x="p.x" :y="p.y + (p.y < 170 ? -19 : 49)" text-anchor="middle" class="desc">{{ p.d }}</text>
      </g>
    </svg>
  </div>
</template>

<style scoped>
.svg { width: 100%; height: 340px; display: block; overflow: visible; }
.bed { fill: none; stroke: rgba(0, 68, 148, .08); stroke-width: 16; stroke-linejoin: round; stroke-linecap: round; }
.line { fill: none; stroke: url(#vt-line); stroke-width: 7; stroke-linejoin: round; stroke-linecap: round;
  stroke-dasharray: 100; stroke-dashoffset: 100; }
.line.on { animation: draw 2.8s ease-out .3s forwards; }
.line.still { stroke-dashoffset: 0; }
@keyframes draw { to { stroke-dashoffset: 0 } }
.runner { fill: #FFD617; stroke: #004494; stroke-width: 2; }
.hub-c { fill: #004494; stroke: #FFD617; stroke-width: 3; }
.hub-s { font-family: var(--bn-font); font-weight: 700; font-size: 10.5px; fill: var(--c-heading); }
.hub-s2 { font-family: var(--bn-font); font-size: 10.5px; fill: var(--c-ink-mod); }
.hub-t { font-family: var(--bn-font); font-weight: 700; font-size: 22px; fill: #fff; }
.stop { opacity: .15; transition: opacity .4s ease; }
.stop.on { opacity: 1; }
.stop.on .st { animation: ping .6s cubic-bezier(.3, 1.6, .5, 1); }
@keyframes ping { from { r: 4 } }
.st { fill: #fff; stroke-width: 4; }
.num { font-family: var(--bn-font); font-weight: 700; font-size: 13px; }
.lab { font-family: var(--bn-font); font-weight: 600; font-size: 15px; fill: var(--c-ink); }
.desc { font-size: 12px; fill: var(--c-ink-mod); }
</style>
