<script setup>
defineProps({
  course: Object
})
const emit = defineEmits(['viewDetails', 'submitAssignment'])
</script>

<template>
  <div class="flex flex-col rounded-[24px] border border-slate-200 bg-white p-6 sm:p-8 shadow-sm transition-shadow hover:shadow-md dark:border-slate-800 dark:bg-slate-800">
    
    <!-- Header -->
    <div class="mb-5 flex items-center justify-between">
      <span class="inline-flex items-center rounded-full bg-indigo-50 px-3 py-1 text-xs font-bold text-indigo-600 dark:bg-indigo-900/40 dark:text-indigo-300">
        {{ course?.code }}
      </span>
      <span class="inline-flex items-center rounded-full bg-amber-100/50 px-3 py-1 text-xs font-bold text-amber-600 dark:bg-amber-900/40 dark:text-amber-400">
        {{ course?.status }}
      </span>
    </div>
    
    <!-- Title & Description -->
    <h3 class="mb-3 text-xl font-bold text-slate-900 dark:text-white">{{ course?.name }}</h3>
    <p class="mb-8 flex-grow text-sm leading-relaxed text-slate-600 dark:text-slate-300">
      {{ course?.description }}
    </p>

    <!-- Progress Section -->
    <div class="mb-8">
      <div class="mb-2 flex items-center justify-between text-sm">
        <span class="font-medium text-slate-500 dark:text-slate-400">Progress</span>
        <span class="font-bold text-slate-900 dark:text-white">{{ course?.progress || 0 }}%</span>
      </div>
      <div class="h-3 w-full overflow-hidden rounded-full bg-slate-100 dark:bg-slate-700">
        <div class="h-full rounded-full bg-indigo-600 transition-all duration-1000 ease-out dark:bg-indigo-500" :style="{ width: `${course?.progress || 0}%` }"></div>
      </div>
    </div>

    <!-- Buttons -->
    <div class="flex flex-wrap items-center gap-3 mt-auto">
      <button @click="emit('viewDetails', course)" class="rounded-xl bg-indigo-600 px-5 py-2.5 text-sm font-semibold text-white transition hover:bg-indigo-700 active:scale-95 shadow-sm shadow-indigo-200 dark:shadow-none">
        View Course Details
      </button>
      <button @click="emit('submitAssignment')" class="rounded-xl border border-slate-200 bg-white px-5 py-2.5 text-sm font-semibold text-slate-700 transition hover:bg-slate-50 active:scale-95 dark:border-slate-600 dark:bg-slate-700 dark:text-slate-200 dark:hover:bg-slate-600">
        Submit Assignment
      </button>
    </div>

  </div>
</template>