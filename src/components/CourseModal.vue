<script setup>
defineProps({
  isOpen: Boolean,
  course: Object
})
const emit = defineEmits(['close'])
</script>

<template>
  <transition
    enter-active-class="transition duration-300 ease-out"
    enter-from-class="opacity-0"
    enter-to-class="opacity-100"
    leave-active-class="transition duration-200 ease-in"
    leave-from-class="opacity-100"
    leave-to-class="opacity-0"
  >
    <!-- คลิกที่พื้นหลังสีดำ -->
    <div v-if="isOpen" @click.self="emit('close')" class="fixed inset-0 z-50 
    flex items-center justify-center bg-slate-900/40 backdrop-blur-sm p-4">
      
      <transition
        enter-active-class="transition duration-300 ease-out delay-75"
        enter-from-class="opacity-0 translate-y-8 scale-95"
        enter-to-class="opacity-100 translate-y-0 scale-100"
        leave-active-class="transition duration-200 ease-in"
        leave-from-class="opacity-100 translate-y-0 scale-100"
        leave-to-class="opacity-0 translate-y-4 scale-95"
      >
        <!-- Modal Container -->
        <div v-if="isOpen" class="relative w-full max-w-lg rounded-[24px] 
        bg-white p-8 shadow-2xl dark:bg-slate-800">
          
          <!-- กดกากบาท มุมขวาบน -->
          <button @click="emit('close')" class="absolute right-6 top-6 text-slate-400 transition hover:text-slate-600 dark:hover:text-slate-200">
            <svg class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>

          <!-- Badge รหัสวิชา -->
          <div class="mb-4 inline-flex items-center rounded-full bg-indigo-50 px-3 py-1 text-xs font-bold text-indigo-600 dark:bg-indigo-900/40 dark:text-indigo-300">
            {{ course?.code }}
          </div>
          
          <!-- ชื่อวิชา และ รายละเอียด -->
          <h2 class="mb-4 text-2xl font-bold text-slate-900 dark:text-white">{{ course?.name }}</h2>
          <p class="mb-8 text-base leading-relaxed text-slate-600 dark:text-slate-300">
            {{ course?.description }}
          </p>
          
          <!-- กล่อง Learning Progress -->
          <div class="mb-8 rounded-2xl bg-slate-50 p-5 dark:bg-slate-700/40">
            <h4 class="mb-3 text-sm font-semibold text-slate-700 dark:text-slate-200">Learning Progress</h4>
            
            <!-- Progress Bar -->
            <div class="mb-2 h-3 w-full overflow-hidden rounded-full bg-slate-200 dark:bg-slate-600">
              <div 
                class="h-full rounded-full bg-indigo-600 transition-all duration-1000 ease-out dark:bg-indigo-500" 
                :style="{ width: `${course?.progress || 0}%` }"
              ></div>
            </div>
            
            <p class="text-sm text-slate-500 dark:text-slate-400">
              {{ course?.progress || 0 }}% completed
            </p>
          </div>

          <!-- ปุ่ม Actions ด้านล่าง -->
          <div class="flex justify-end gap-3">
            <!-- ปิดวิธีที่ 3: กดปุ่ม Close -->
            <button @click="emit('close')" class="rounded-xl border border-slate-200 bg-white px-5 py-2.5 text-sm font-semibold text-slate-700 transition hover:bg-slate-50 active:scale-95 dark:border-slate-600 dark:bg-slate-700 dark:text-slate-200 dark:hover:bg-slate-600">
              Close
            </button>
            
            <!-- ปุ่ม Start Learning -->
            <button class="rounded-xl bg-indigo-600 px-5 py-2.5 text-sm font-semibold text-white transition hover:bg-indigo-700 active:scale-95 shadow-sm shadow-indigo-200 dark:shadow-none">
              Start Learning
            </button>
          </div>

        </div>
      </transition>
    </div>
  </transition>
</template>