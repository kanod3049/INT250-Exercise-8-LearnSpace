<script setup>
import { watch } from 'vue'

const props = defineProps({
  show: Boolean,
  title: { type: String, default: 'Assignment submitted' },
  description: { type: String, default: 'Great work! Your assignment is now submitted successfully.' }
})

const emit = defineEmits(['update:show'])

watch(() => props.show, (newVal) => {
  if (newVal) {
    setTimeout(() => {
      emit('update:show', false)
    }, 3000)
  }
})
</script>

<template>
  <transition
    enter-active-class="transform ease-out duration-300 transition"
    enter-from-class="translate-y-10 opacity-0 sm:translate-y-0 sm:translate-x-10"
    enter-to-class="translate-y-0 opacity-100 sm:translate-x-0"
    leave-active-class="transition ease-in duration-200"
    leave-from-class="opacity-100"
    leave-to-class="opacity-0 sm:translate-x-10"
  >
    <div v-if="show" class="fixed bottom-4 right-4 z-50 flex w-full max-w-sm items-start gap-4 rounded-[20px] 
    border border-emerald-100 bg-white p-4 shadow-xl sm:w-auto dark:border-emerald-700 dark:bg-slate-800">
      
      <!-- ไอคอนเครื่องหมายถูก (ขยายขนาดขึ้นเล็กน้อยให้สมดุลกับข้อความ 2 บรรทัด) -->
      <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-2xl bg-[#e6f8ef] text-emerald-600 dark:bg-emerald-500/20 dark:text-emerald-400">
        <svg class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
        </svg>
      </div>
      
      <!-- ส่วนข้อความ -->
      <div class="flex-1 pt-0.5">
        <h4 class="text-base font-semibold text-slate-800 dark:text-white">
          {{ title }}
        </h4>
        <p class="mt-1 text-sm text-slate-500 dark:text-slate-400 leading-relaxed">
          {{ description }}
        </p>
      </div>
      
      <!-- ปุ่มกากบาท -->
      <button @click="emit('update:show', false)" class="mt-0.5 shrink-0 text-slate-400 transition-colors hover:text-slate-700 dark:hover:text-slate-200">
        <svg class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
      
    </div>
  </transition>
</template>