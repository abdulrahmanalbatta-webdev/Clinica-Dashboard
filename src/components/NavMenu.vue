<template>
  <nav dir="rtl" class="bg-white shadow-md sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <!-- Logo -->
        <div class="flex-shrink-0">
          <a
            href="#"
            class="text-3xl font-extrabold text-blue-600 tracking-wide"
            style="letter-spacing: -0.5px"
          >
            كلينيكا
          </a>
        </div>

        <!-- Desktop Nav Links -->
        <div class="hidden md:flex items-center gap-6">
          <a
            v-for="link in navLinks"
            :key="link.label"
            :href="link.href"
            class="text-gray-700 hover:text-blue-600 text-sm font-medium transition-colors duration-200 relative group"
          >
            {{ link.label }}
            <span
              class="absolute -bottom-1 right-0 w-0 h-0.5 bg-blue-600 transition-all duration-300 group-hover:w-full"
            ></span>
          </a>
        </div>

        <!-- Desktop Actions -->
        <div class="hidden md:flex items-center gap-3">
          <!-- Dark Mode Toggle -->
          <button
            @click="toggleDark"
            class="p-2 rounded-full text-gray-500 hover:text-blue-600 hover:bg-blue-50 transition-all duration-200"
            :title="isDark ? 'الوضع الفاتح' : 'الوضع الداكن'"
          >
            <svg
              v-if="!isDark"
              xmlns="http://www.w3.org/2000/svg"
              class="w-5 h-5"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M21 12.79A9 9 0 1111.21 3a7 7 0 009.79 9.79z"
              />
            </svg>
            <svg
              v-else
              xmlns="http://www.w3.org/2000/svg"
              class="w-5 h-5"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364-6.364l-.707.707M6.343 17.657l-.707.707M17.657 17.657l-.707-.707M6.343 6.343l-.707-.707M12 7a5 5 0 100 10A5 5 0 0012 7z"
              />
            </svg>
          </button>

          <!-- Login -->
          <a
            href="#"
            class="text-sm font-medium text-blue-600 hover:text-blue-800 transition-colors duration-200"
          >
            تسجيل الدخول
          </a>

          <!-- CTA Button -->
          <a
            href="#"
            class="bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold px-5 py-2 rounded-full transition-all duration-200 shadow-md hover:shadow-lg hover:scale-105"
          >
            ابدأ الآن
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          @click="toggleMenu"
          class="md:hidden p-2 rounded-lg text-gray-600 hover:text-blue-600 hover:bg-blue-50 transition-all duration-200"
          aria-label="القائمة"
        >
          <svg
            class="w-6 h-6 transition-transform duration-300"
            :class="{ 'rotate-90': isOpen }"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              v-if="!isOpen"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M4 6h16M4 12h16M4 18h16"
            />
            <path
              v-else
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M6 18L18 6M6 6l12 12"
            />
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <transition
      enter-active-class="transition-all duration-300 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition-all duration-200 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <div v-if="isOpen" class="md:hidden bg-white border-t border-gray-100 shadow-lg">
        <div class="px-4 py-4 flex flex-col gap-1">
          <a
            v-for="link in navLinks"
            :key="link.label"
            :href="link.href"
            @click="isOpen = false"
            class="text-gray-700 hover:text-blue-600 hover:bg-blue-50 px-3 py-2.5 rounded-lg text-sm font-medium transition-all duration-200 text-right"
          >
            {{ link.label }}
          </a>

          <hr class="my-2 border-gray-100" />

          <!-- Mobile Actions -->
          <div class="flex flex-col gap-2">
            <a
              href="#"
              class="text-center text-sm font-medium text-blue-600 hover:text-blue-800 px-3 py-2.5 rounded-lg hover:bg-blue-50 transition-all duration-200"
            >
              تسجيل الدخول
            </a>
            <a
              href="#"
              class="text-center bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold px-5 py-2.5 rounded-full transition-all duration-200 shadow-md"
            >
              ابدأ الآن
            </a>
          </div>

          <!-- Dark Mode Mobile -->
          <button
            @click="toggleDark"
            class="flex items-center justify-end gap-2 text-sm text-gray-600 hover:text-blue-600 px-3 py-2.5 rounded-lg hover:bg-blue-50 transition-all duration-200 mt-1"
          >
            <span>{{ isDark ? 'الوضع الفاتح' : 'الوضع الداكن' }}</span>
            <svg
              v-if="!isDark"
              xmlns="http://www.w3.org/2000/svg"
              class="w-4 h-4"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M21 12.79A9 9 0 1111.21 3a7 7 0 009.79 9.79z"
              />
            </svg>
            <svg
              v-else
              xmlns="http://www.w3.org/2000/svg"
              class="w-4 h-4"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364-6.364l-.707.707M6.343 17.657l-.707.707M17.657 17.657l-.707-.707M6.343 6.343l-.707-.707M12 7a5 5 0 100 10A5 5 0 0012 7z"
              />
            </svg>
          </button>
        </div>
      </div>
    </transition>
  </nav>
</template>

<script>
export default {
  name: 'KlinicaNavbar',

  data() {
    return {
      isOpen: false,
      isDark: false,
      navLinks: [
        { label: 'المميزات', href: '#features' },
        { label: 'الأسعار', href: '#pricing' },
        { label: 'التقييمات', href: '#reviews' },
        { label: 'الأسئلة الشائعة', href: '#faq' },
      ],
    }
  },

  methods: {
    toggleMenu() {
      this.isOpen = !this.isOpen
    },

    toggleDark() {
      this.isDark = !this.isDark
      document.documentElement.classList.toggle('dark', this.isDark)
    },

    handleResize() {
      if (window.innerWidth >= 768) {
        this.isOpen = false
      }
    },

    handleClickOutside(event) {
      if (!this.$el.contains(event.target)) {
        this.isOpen = false
      }
    },
  },

  mounted() {
    window.addEventListener('resize', this.handleResize)
    document.addEventListener('click', this.handleClickOutside)
  },

  beforeUnmount() {
    window.removeEventListener('resize', this.handleResize)
    document.removeEventListener('click', this.handleClickOutside)
  },
}
</script>
