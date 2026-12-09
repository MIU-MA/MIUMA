<script setup lang="ts">
const localePath = useLocalePath()

const gongde = ref(0)
const stamps = ref<string[]>([])

const STAMP_KEY = 'muyu-stamps'
const GONGDE_KEY = 'muyu-gongde'

onMounted(() => {
  gongde.value = Number(localStorage.getItem(GONGDE_KEY) || 0)
  stamps.value = JSON.parse(localStorage.getItem(STAMP_KEY) || '[]')
})

let striking = false
function strike() {
  striking = true
  setTimeout(() => (striking = false), 180)
  gongde.value++
  localStorage.setItem(GONGDE_KEY, String(gongde.value))
  const now = new Date()
  const pad = (n: number) => String(n).padStart(2, '0')
  stamps.value = [
    `木鱼到此一游 · ${now.getFullYear()}-${pad(now.getMonth() + 1)}-${pad(now.getDate())} ${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`,
    ...stamps.value,
  ].slice(0, 6)
  localStorage.setItem(STAMP_KEY, JSON.stringify(stamps.value))
}
</script>

<template>
  <main class="px-4 sm:px-6 min-h-[calc(100vh-3rem)] flex items-center justify-center relative overflow-hidden">
    <div class="absolute inset-0 z-0 opacity-[0.03] pointer-events-none"
         style="background-image: radial-gradient(#000 1px, transparent 1px); background-size: 32px 32px;">
    </div>

    <span class="absolute top-6 left-6 w-4 h-4 border-t-2 border-l-2 border-black dark:border-white pointer-events-none"></span>
    <span class="absolute top-6 right-6 w-4 h-4 border-t-2 border-r-2 border-black dark:border-white pointer-events-none"></span>
    <span class="absolute bottom-6 left-6 w-4 h-4 border-b-2 border-l-2 border-black dark:border-white pointer-events-none"></span>
    <span class="absolute bottom-6 right-6 w-4 h-4 border-b-2 border-r-2 border-black dark:border-white pointer-events-none"></span>

    <div class="relative z-10 w-full max-w-2xl mx-auto text-center py-16">
      <p class="font-mono text-[10px] uppercase tracking-[0.4em] text-zinc-500 mb-3">MIUMA.TOP / 功德无量</p>
      <h1 class="font-mono text-3xl sm:text-4xl font-bold tracking-[0.2em] select-none">木鱼到此一游</h1>
      <div class="mx-auto my-6 h-px w-48 bg-black dark:bg-white"></div>

      <!-- 木鱼：点它 -->
      <button
        type="button"
        class="relative mx-auto block cursor-pointer select-none transition-transform duration-150 focus:outline-none"
        :class="striking ? 'scale-95' : 'hover:scale-[1.03]'"
        :aria-label="`敲木鱼，功德 ${gongde}`"
        @click="strike"
      >
        <!-- 鱼槌 -->
        <svg viewBox="0 0 240 180" class="w-60 sm:w-72 h-auto">
          <g class="origin-[190px_30px] transition-transform duration-150" :class="striking ? 'rotate-[24deg]' : 'rotate-0'">
            <rect x="176" y="8" width="14" height="70" rx="7" fill="currentColor" />
            <circle cx="183" cy="12" r="12" fill="currentColor" />
          </g>
          <!-- 鱼身 -->
          <path d="M18 108 C18 62 58 34 104 34 C150 34 190 62 190 108 C190 138 152 154 104 154 C56 154 18 138 18 108 Z"
                fill="currentColor" />
          <!-- 鱼口 -->
          <path d="M48 122 Q104 142 160 122" fill="none" stroke="white" stroke-width="7" stroke-linecap="round"
                class="stroke-white dark:stroke-black" />
          <!-- 鱼柄 -->
          <rect x="96" y="18" width="16" height="22" rx="6" fill="currentColor" />
        </svg>
        <span class="absolute inset-x-0 -bottom-2 font-mono text-[10px] uppercase tracking-[0.3em] text-zinc-500">
          敲一下
        </span>
      </button>

      <p class="mt-8 font-mono text-sm tracking-widest">
        功德 <span class="text-lg font-bold">+{{ gongde }}</span>
      </p>

      <ul v-if="stamps.length" class="mt-6 space-y-1 font-mono text-[11px] text-zinc-500">
        <li v-for="(s, i) in stamps" :key="i">{{ s }}</li>
      </ul>

      <div class="mt-10 flex items-center justify-center gap-3 font-mono text-[10px] uppercase tracking-wider">
        <NuxtLink
          :to="localePath('/news')"
          class="px-3 py-2 bg-white dark:bg-black border border-black dark:border-white shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] dark:shadow-[3px_3px_0px_0px_rgba(255,255,255,1)] hover:-translate-x-0.5 hover:-translate-y-0.5 hover:shadow-[5px_5px_0px_0px_rgba(0,0,0,1)] dark:hover:shadow-[5px_5px_0px_0px_rgba(255,255,255,1)] transition-all"
        >{{ $t('nav.articles') }}</NuxtLink>
        <NuxtLink
          :to="localePath('/friendlink')"
          class="px-3 py-2 bg-white dark:bg-black border border-black dark:border-white shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] dark:shadow-[3px_3px_0px_0px_rgba(255,255,255,1)] hover:-translate-x-0.5 hover:-translate-y-0.5 hover:shadow-[5px_5px_0px_0px_rgba(255,255,255,1)] dark:hover:shadow-[5px_5px_0px_0px_rgba(255,255,255,1)] transition-all"
        >{{ $t('nav.friendlink') }}</NuxtLink>
        <a
          href="https://github.com/MIU-MA" target="_blank" rel="noopener noreferrer"
          class="px-3 py-2 bg-white dark:bg-black border border-black dark:border-white shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] dark:shadow-[3px_3px_0px_0px_rgba(255,255,255,1)] hover:-translate-x-0.5 hover:-translate-y-0.5 hover:shadow-[5px_5px_0px_0px_rgba(255,255,255,1)] dark:hover:shadow-[5px_5px_0px_0px_rgba(255,255,255,1)] transition-all"
        >GitHub &rarr;</a>
      </div>
    </div>
  </main>
</template>