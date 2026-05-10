<script setup>
import { ref } from 'vue'
import UserDropdown from './UserDropdown.vue'

const isMobileMenuOpen = ref(false)
const isDarkMode = ref(false)

const toggleDarkMode = () => {
  isDarkMode.value = !isDarkMode.value
  if (isDarkMode.value) {
    document.documentElement.classList.add('dark')
  } else {
    document.documentElement.classList.remove('dark')
  }
}
</script>

<template>
  <header class="sticky top-0 z-30 border-b border-slate-200 bg-white/90 backdrop-blur dark:border-slate-800 dark:bg-slate-900/90 transition-colors duration-300">
    <nav class="mx-auto flex max-w-7xl items-center justify-between gap-3 px-4 py-3 md:px-6 md:py-4">
      <a href="#" class="flex items-center gap-2">
        <div class="flex h-10 w-10 items-center justify-center rounded-2xl bg-indigo-600 text-sm font-bold text-white shadow-sm transition-transform hover:scale-105">
          LS
        </div>
        <div>
          <h1 class="text-lg font-bold leading-tight text-slate-900 dark:text-white">LearnSpace</h1>
          <p class="text-sm text-slate-500 dark:text-slate-400">Student Dashboard</p>
        </div>
      </a>

      <ul class="hidden items-center gap-8 text-sm font-medium text-slate-600 md:flex dark:text-slate-300">
        <li><a href="#" class="transition hover:text-indigo-600 dark:hover:text-indigo-400">Dashboard</a></li>
        <li><a href="#" class="transition hover:text-indigo-600 dark:hover:text-indigo-400">Courses</a></li>
        <li><a href="#" class="transition hover:text-indigo-600 dark:hover:text-indigo-400">Assignments</a></li>
        <li><a href="#" class="transition hover:text-indigo-600 dark:hover:text-indigo-400">Progress</a></li>
      </ul>

      <!-- Right Section: Dark Mode Toggle + User Dropdown + Mobile Hamburger -->
      <div class="flex items-center gap-3 sm:gap-4">
        
        <!-- Dark Mode Toggle Button -->
        <button 
          @click="toggleDarkMode" 
          class="flex h-9 w-9 items-center justify-center rounded-full border border-slate-200 bg-slate-50 text-slate-500 shadow-sm transition-all hover:bg-white hover:text-indigo-600 hover:shadow active:scale-95 dark:border-slate-700 dark:bg-slate-800 dark:text-slate-400 dark:hover:bg-slate-700 dark:hover:text-indigo-400"
          aria-label="Toggle Dark Mode"
        >
          <!-- Sun Icon -->
          <svg v-if="isDarkMode" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="h-5 w-5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v2.25m6.364.386-1.591 1.591M21 12h-2.25m-.386 6.364-1.591-1.591M12 18.75V21m-4.773-4.227-1.591 1.591M5.25 12H3m4.227-4.773L5.636 5.636M15.75 12a3.75 3.75 0 1 1-7.5 0 3.75 3.75 0 0 1 7.5 0Z" />
          </svg>
          <!-- Moon Icon -->
          <svg v-else xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="h-5 w-5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21.752 15.002A9.72 9.72 0 0 1 18 15.75c-5.385 0-9.75-4.365-9.75-9.75 0-1.33.266-2.597.748-3.752A9.753 9.753 0 0 0 3 11.25C3 16.635 7.365 21 12.75 21a9.753 9.753 0 0 0 9.002-5.998Z" />
          </svg>
        </button>

        <div class="hidden md:block">
          <UserDropdown />
        </div>

        <button @click="isMobileMenuOpen = !isMobileMenuOpen" class="md:hidden p-2 text-slate-600 dark:text-slate-300">
          <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path v-if="!isMobileMenuOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
            <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </nav>

    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <div v-if="isMobileMenuOpen" class="md:hidden border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 px-4 py-4 space-y-4 shadow-lg absolute w-full">
        <div class="flex flex-col gap-3 text-sm font-medium text-slate-600 dark:text-slate-300">
          <a href="#" class="block hover:text-indigo-600 dark:hover:text-indigo-400">Dashboard</a>
          <a href="#" class="block hover:text-indigo-600 dark:hover:text-indigo-400">Courses</a>
          <a href="#" class="block hover:text-indigo-600 dark:hover:text-indigo-400">Assignments</a>
          <a href="#" class="block hover:text-indigo-600 dark:hover:text-indigo-400">Progress</a>
        </div>
        <div class="pt-4 border-t border-slate-100 dark:border-slate-800">
          <UserDropdown />
        </div>
      </div>
    </transition>
  </header>
</template>