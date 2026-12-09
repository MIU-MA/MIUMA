<script setup lang="ts">
useHead({ title: '木鱼到此一游' })
</script>

<template>
  <main class="min-h-[calc(100vh-3rem)] flex flex-col items-center justify-center gap-12 bg-white dark:bg-black">
    <svg viewBox="0 0 240 180" class="w-40 sm:w-56 h-auto text-black dark:text-white" aria-label="木鱼">
      <rect x="96" y="18" width="16" height="22" rx="6" fill="currentColor" />
      <path
        d="M18 108 C18 62 58 34 104 34 C150 34 190 62 190 108 C190 138 152 154 104 154 C56 154 18 138 18 108 Z"
        fill="currentColor"
      />
      <path
        d="M48 122 Q104 142 160 122"
        fill="none"
        stroke-width="7"
        stroke-linecap="round"
        class="stroke-white dark:stroke-black"
      />
    </svg>
    <h1 class="font-mono text-2xl sm:text-3xl font-bold tracking-[0.35em] select-none">木鱼到此一游</h1>
  </main>
</template>