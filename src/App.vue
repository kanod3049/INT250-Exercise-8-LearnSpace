<script setup>
import { ref } from 'vue'

import AppNavbar from './components/AppNavbar.vue'
import StatCard from './components/StatCard.vue'
import CourseCard from './components/CourseCard.vue'
import CourseModal from './components/CourseModal.vue'
import ToastNotification from './components/ToastNotification.vue'

// --- State Management ---
const stats = ref([
  { id: 1, title: 'Active Courses', value: 3 },
  { id: 2, title: 'Pending Assignments', value: 2 },
  { id: 3, title: 'Completed Tasks', value: 8 },
  { id: 4, title: 'Overall Progress', value: 72, suffix: '%' }
])

// ข้อมูลรายวิชา 
const courses = ref([
  {
    id: 1,
    code: 'INT250',
    name: 'CSS Framework',
    description: 'Learn how to build responsive and interactive web applications using Vue.js and Tailwind CSS.',
    progress: 72,
    status: 'In Progress'
  },
  {
    id: 2,
    code: 'INT161',
    name: 'Object-Oriented Programming',
    description: 'Practice Java programming, object-oriented design, and software development principles.',
    progress: 58,
    status: 'In Progress'
  }
])

// จัดการ State ของ Modal
const isModalOpen = ref(false)
const selectedCourse = ref(null)

const openModal = (course) => {
  selectedCourse.value = course
  isModalOpen.value = true
}

const closeModal = () => {
  isModalOpen.value = false
  setTimeout(() => {
    selectedCourse.value = null
  }, 300)
}

// จัดการ State ของ Toast Notification
const showToast = ref(false) 

const triggerSubmitToast = () => {
  showToast.value = true
}
</script>

<template>
  <!-- Wrapper Dark/Light Mode -->
  <div class="min-h-screen bg-slate-50 text-slate-900 transition-colors duration-300 dark:bg-slate-900 dark:text-slate-100 pb-12">
    
    <!-- Navbar Component -->
    <AppNavbar />

    <!-- Main Content Container -->
    <main class="mx-auto max-w-7xl px-4 py-8 md:px-6">
      
      <!-- Welcome Banner -->
      <section class="relative overflow-hidden rounded-3xl bg-gradient-to-r from-indigo-600 to-purple-600 p-8 text-white shadow-lg sm:p-10 mb-10 transition-transform duration-300 hover:shadow-xl">
        <div class="relative z-10">
          <p class="mb-2 text-indigo-100 flex items-center gap-2">
            Welcome back, Student <span class="text-xl">👋</span>
          </p>
          <h2 class="mb-4 text-3xl font-bold tracking-tight sm:text-4xl md:text-5xl">
            Continue your learning journey today.
          </h2>
          <p class="mb-8 max-w-2xl text-indigo-100 sm:text-lg">
            Track your courses, review assignments, and monitor your learning progress in one place.
          </p>
          <button class="rounded-full bg-white px-6 py-3 text-sm font-semibold text-indigo-600 transition hover:bg-indigo-50 shadow-sm active:scale-95">
            View My Courses
          </button>
        </div>
        
        <!-- ด้านใน Banner -->
        <div class="absolute -right-20 -top-20 h-64 w-64 rounded-full bg-white/10 blur-3xl pointer-events-none"></div>
        <div class="absolute -bottom-20 right-20 h-64 w-64 rounded-full bg-purple-500/30 blur-3xl pointer-events-none"></div>
      </section>

      <!-- Stats Grid Section -->
      <section class="mb-12 grid grid-cols-1 gap-4 sm:grid-cols-2 md:grid-cols-4">
        <!-- วนลูปสร้าง StatCard และโยน Props ลงไป -->
        <StatCard 
          v-for="stat in stats" 
          :key="stat.id"
          :title="stat.title"
          :end-value="stat.value"
          :suffix="stat.suffix"
        />
      </section>

      <!-- My Courses Section -->
      <section>
        <div class="mb-6">
          <h3 class="text-2xl font-bold">My Courses</h3>
          <p class="text-slate-500 dark:text-slate-400 mt-1">Review your course progress and assignment status.</p>
        </div>
        
        <div class="grid grid-cols-1 gap-6 md:grid-cols-2">
          <!-- วนลูปสร้าง CourseCard รับ Event เมื่อมีการคลิกปุ่ม -->
          <CourseCard 
            v-for="course in courses" 
            :key="course.id"
            :course="course"
            @view-details="openModal"
            @submit-assignment="triggerSubmitToast"
          />
        </div>
      </section>

    </main>

    <!-- Overlay Components -->
    
    <!-- Modal แสดงรายละเอียดคอร์ส -->
    <CourseModal 
      :is-open="isModalOpen" 
      :course="selectedCourse" 
      @close="closeModal" 
    />
    
    <ToastNotification 
      v-model:show="showToast" 
    />

  </div>
</template>

<style>
html, body {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
}
</style>