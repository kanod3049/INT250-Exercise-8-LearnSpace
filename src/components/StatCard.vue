<script setup>
import { ref, onMounted } from 'vue'

const props = defineProps({
  title: String,
  endValue: Number,
  suffix: { type: String, default: '' }
})

const displayValue = ref(0)

// แอนิเมชันตัวเลขวิ่งขึ้น
onMounted(() => {
  if (props.endValue > 0) {
    let start = 0
    const duration = 1500 
    const stepTime = Math.max(Math.floor(duration / props.endValue), 10)
    const timer = setInterval(() => {
      start += Math.ceil(props.endValue / 50) 
      if (start >= props.endValue) {
        displayValue.value = props.endValue
        clearInterval(timer)
      } else {
        displayValue.value = start
      }
    }, stepTime)
  }
})
</script>

<template>
  <div class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm transition-all hover:shadow-md hover:-translate-y-1 dark:border-slate-800 dark:bg-slate-800">
    <p class="text-sm font-medium text-slate-500 dark:text-slate-400">{{ title }}</p>
    <p class="mt-2 text-3xl font-bold text-slate-900 dark:text-white">
      {{ displayValue }}{{ suffix }}
    </p>
  </div>
</template>