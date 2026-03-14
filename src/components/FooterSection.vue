<template>
  <footer dir="rtl" class="bg-blue-700 text-white px-4 py-14">
    <div class="max-w-6xl mx-auto">
      <!-- Top Grid -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
        <!-- Logo & Description -->
        <div class="flex flex-col gap-4">
          <a href="#" class="text-3xl font-extrabold text-white"> كلينيكا </a>
          <p class="text-blue-200 text-sm leading-relaxed">
            منصة متكاملة لإدارة العيادات الطبية بكفاءة واحترافية
          </p>
          <!-- Social Icons -->
          <div class="flex items-center gap-3 mt-2">
            <a
              v-for="social in socials"
              :key="social.name"
              :href="social.href"
              class="w-9 h-9 rounded-full bg-blue-600 hover:bg-white hover:text-blue-700 text-white flex items-center justify-center transition-all duration-200"
              :title="social.name"
            >
              <span v-html="social.icon"></span>
            </a>
          </div>
        </div>

        <!-- Links Columns -->
        <div v-for="col in columns" :key="col.title" class="flex flex-col gap-3">
          <h4 class="font-bold text-white text-base mb-1">{{ col.title }}</h4>
          <a
            v-for="link in col.links"
            :key="link.label"
            :href="link.href"
            class="text-blue-200 hover:text-white text-sm transition-colors duration-200"
          >
            {{ link.label }}
          </a>
        </div>
      </div>

      <!-- Divider -->
      <div class="border-t border-blue-600 pt-6 text-center">
        <p class="text-blue-300 text-sm">{{ currentYear }} كلينيكا &bull; جميع الحقوق محفوظة</p>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'FooterSection',

  data() {
    return {
      columns: [
        {
          title: 'المنتج',
          links: [
            { label: 'المميزات', href: '#features' },
            { label: 'الأسعار', href: '#pricing' },
            { label: 'التحديثات', href: '#' },
          ],
        },
        {
          title: 'الشركة',
          links: [
            { label: 'من نحن', href: '#' },
            { label: 'أعمل بنا', href: '#' },
            { label: 'المقالات', href: '#' },
          ],
        },
        {
          title: 'الدعم',
          links: [
            { label: 'مركز المساعدة', href: '#' },
            { label: 'الشروط والأحكام', href: '#' },
            { label: 'سياسة الخصوصية', href: '#' },
          ],
        },
      ],

      socials: [
        {
          name: 'Facebook',
          href: '#',
          icon: `<svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
            <path d="M18 2h-3a5 5 0 00-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 011-1h3z"/>
          </svg>`,
        },
        {
          name: 'LinkedIn',
          href: '#',
          icon: `<svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
            <path d="M16 8a6 6 0 016 6v7h-4v-7a2 2 0 00-2-2 2 2 0 00-2 2v7h-4v-7a6 6 0 016-6zM2 9h4v12H2z"/>
            <circle cx="4" cy="4" r="2"/>
          </svg>`,
        },
        {
          name: 'WhatsApp',
          href: '#',
          icon: `<svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
            <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/>
            <path d="M12 0C5.373 0 0 5.373 0 12c0 2.138.563 4.14 1.539 5.874L0 24l6.278-1.517A11.955 11.955 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.891 0-3.659-.502-5.189-1.378l-.371-.22-3.853.931.974-3.734-.242-.384A9.944 9.944 0 012 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/>
          </svg>`,
        },
      ],
    }
  },

  computed: {
    currentYear() {
      return new Date().getFullYear()
    },
  },
}
</script>
