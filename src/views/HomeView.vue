<template>
  <div dir="rtl">
    <!-- Hero Section -->
    <section class="min-h-screen bg-white flex items-center justify-center px-4">
      <div class="max-w-3xl mx-auto text-center flex flex-col items-center gap-6">
        <div
          class="inline-flex items-center gap-2 bg-blue-50 border border-blue-200 text-blue-600 text-sm font-medium px-4 py-1.5 rounded-full"
        >
          <span class="w-2 h-2 bg-blue-500 rounded-full animate-pulse"></span>
          تجربة رحلة العيادات الطبية الأولى
        </div>

        <h1 class="text-4xl sm:text-5xl font-extrabold text-gray-900 leading-tight">
          نظام متكامل لإدارة عيادتك الطبية
          <br />
          <span class="text-blue-600">بكفاءة وسهولة</span>
        </h1>

        <p class="text-gray-500 text-base sm:text-lg max-w-xl leading-relaxed">
          وفر وقتك وركز على مرضاك. منصة شاملة لإدارة المواعيد، الملفات الطبية، الفواتير والتقارير
          التحليلية.
        </p>

        <button
          class="bg-blue-600 hover:bg-blue-700 text-white font-semibold px-8 py-3 rounded-full transition-all duration-200 shadow-lg hover:shadow-blue-300 hover:scale-105 text-sm sm:text-base"
        >
          ابدأ تجربتك المجانية
        </button>

        <div class="flex flex-col items-center gap-1 mt-2">
          <div class="flex items-center -space-x-2 space-x-reverse">
            <div
              v-for="(avatar, i) in avatars"
              :key="i"
              class="w-8 h-8 rounded-full border-2 border-white flex items-center justify-center text-white text-xs font-bold"
              :style="{ backgroundColor: avatar.color }"
            >
              {{ avatar.letter }}
            </div>
          </div>
          <p class="text-gray-400 text-xs">تجربة مجانية لمدة 14 يوم &bull; بدون بطاقة ائتمانية</p>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section class="py-20 bg-gray-50 px-4">
      <div class="max-w-6xl mx-auto">
        <div class="text-center mb-12">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 mb-3">مميزات المنصة</h2>
          <p class="text-gray-500 text-base sm:text-lg">
            كل ما تحتاجه لإدارة عيادتك بكفاءة في مكان واحد
          </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="feature in features"
            :key="feature.title"
            class="bg-white rounded-2xl p-6 flex flex-col items-center text-center gap-4 shadow-sm hover:shadow-md transition-shadow duration-300 border border-gray-100"
          >
            <div class="w-14 h-14 bg-blue-50 rounded-xl flex items-center justify-center">
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="w-7 h-7 text-blue-600"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.5"
              >
                <path stroke-linecap="round" stroke-linejoin="round" :d="feature.iconPath" />
              </svg>
            </div>
            <h3 class="text-gray-900 font-bold text-base">{{ feature.title }}</h3>
            <p class="text-gray-500 text-sm leading-relaxed">{{ feature.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Pricing Section -->
    <section class="py-20 bg-white px-4">
      <div class="max-w-6xl mx-auto">
        <div class="text-center mb-10">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 mb-3">خطط الأسعار</h2>
          <p class="text-gray-500 text-base mb-6">اختر الخطة المناسبة لحجم عيادتك</p>
          <div class="inline-flex items-center bg-gray-200 rounded-full p-1 gap-1">
            <button
              @click="billingCycle = 'monthly'"
              :class="
                billingCycle === 'monthly' ? 'bg-blue-600 text-white shadow' : 'text-gray-500'
              "
              class="px-5 py-1.5 rounded-full text-sm font-medium transition-all duration-200"
            >
              شهري
            </button>
            <button
              @click="billingCycle = 'yearly'"
              :class="billingCycle === 'yearly' ? 'bg-blue-600 text-white shadow' : 'text-gray-500'"
              class="px-5 py-1.5 rounded-full text-sm font-medium transition-all duration-200"
            >
              سنوي
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 items-start">
          <div
            v-for="plan in plans"
            :key="plan.name"
            :class="[
              'rounded-2xl p-7 flex flex-col gap-5 border transition-all duration-300 relative',
              plan.featured
                ? 'bg-white border-blue-500 shadow-xl shadow-blue-100'
                : 'bg-white border-gray-100 shadow-sm',
            ]"
          >
            <div v-if="plan.featured" class="absolute -top-4 left-1/2 -translate-x-1/2">
              <span class="bg-blue-600 text-white text-xs font-semibold px-4 py-1 rounded-full"
                >الأكثر شيوعاً</span
              >
            </div>
            <h3 class="text-xl font-extrabold text-gray-900 text-center">{{ plan.name }}</h3>
            <div class="text-center">
              <span class="text-4xl font-extrabold text-gray-900">{{
                billingCycle === 'monthly' ? plan.monthlyPrice : plan.yearlyPrice
              }}</span>
              <span class="text-gray-500 text-sm mr-1">ريال / شهر</span>
            </div>
            <ul class="flex flex-col gap-2.5">
              <li
                v-for="f in plan.features"
                :key="f"
                class="flex items-center gap-2 text-sm text-gray-600"
              >
                <svg
                  class="w-4 h-4 text-blue-500 flex-shrink-0"
                  fill="none"
                  viewBox="0 0 24 24"
                  stroke="currentColor"
                  stroke-width="2.5"
                >
                  <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                </svg>
                {{ f }}
              </li>
            </ul>
            <button
              :class="
                plan.featured
                  ? 'bg-blue-600 hover:bg-blue-700 text-white'
                  : 'bg-gray-100 hover:bg-gray-200 text-gray-800'
              "
              class="w-full py-2.5 rounded-full font-semibold text-sm transition-all duration-200 mt-auto"
            >
              ابدأ الآن
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials Section -->
    <section class="py-20 bg-gray-50 px-4">
      <div class="max-w-6xl mx-auto">
        <div class="text-center mb-12">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 mb-3">آراء عملائنا</h2>
          <p class="text-gray-500 text-base">انضم لآلاف الأطباء الذين يثقون بمنصتنا</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <div
            v-for="testimonial in testimonials"
            :key="testimonial.name"
            class="bg-white border border-gray-100 rounded-2xl p-6 flex flex-col gap-4 hover:shadow-md transition-shadow duration-300"
          >
            <div class="flex gap-1">
              <svg
                v-for="n in 5"
                :key="n"
                class="w-5 h-5 text-yellow-400"
                fill="currentColor"
                viewBox="0 0 20 20"
              >
                <path
                  d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"
                />
              </svg>
            </div>
            <div>
              <h3 class="font-bold text-gray-900 text-base">{{ testimonial.name }}</h3>
              <span class="text-blue-600 text-sm">{{ testimonial.specialty }}</span>
            </div>
            <p class="text-gray-500 text-sm leading-relaxed">{{ testimonial.review }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- FAQ Section -->
    <section class="py-20 bg-white px-4">
      <div class="max-w-3xl mx-auto">
        <div class="text-center mb-12">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 mb-3">الأسئلة الشائعة</h2>
          <p class="text-gray-500 text-base">إجابات على أهم الأسئلة شيوعاً</p>
        </div>

        <div class="flex flex-col gap-3">
          <div
            v-for="(faq, index) in faqs"
            :key="index"
            class="border border-gray-200 rounded-xl overflow-hidden"
          >
            <button
              @click="toggleFaq(index)"
              class="w-full flex items-center justify-between px-5 py-4 text-right bg-white hover:bg-gray-50 transition-colors duration-200"
            >
              <span class="text-gray-800 font-medium text-sm sm:text-base">{{ faq.question }}</span>
              <svg
                class="w-5 h-5 text-gray-400 flex-shrink-0 transition-transform duration-300"
                :class="{ 'rotate-180': faq.open }"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="2"
              >
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <div v-if="faq.open" class="px-5 pb-4 bg-white">
              <p class="text-gray-500 text-sm leading-relaxed">{{ faq.answer }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Newsletter Section -->
    <section class="py-20 bg-gray-100 px-4">
      <div class="max-w-2xl mx-auto text-center flex flex-col items-center gap-6">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-black">ابق على اطلاع</h2>
        <p class="text-black-100 text-base">
          اشترك في نشرتنا البريدية للحصول على آخر التحديثات والنصائح
        </p>

        <div class="flex flex-col sm:flex-row items-center gap-3 w-full max-w-md">
          <input
            v-model="email"
            type="email"
            placeholder="ادخل بريدك الالكتروني"
            class="w-full px-5 py-3 rounded-full text-sm text-gray-800 bg-white outline-none focus:ring-2 focus:ring-white/50 text-right"
          />
          <button
            @click="subscribe"
            class="w-full sm:w-auto bg-blue-600 text-white font-semibold px-6 py-3 rounded-full hover:bg-blue-700 transition-all duration-200 text-sm whitespace-nowrap"
          >
            اشترك الآن
          </button>
        </div>

        <p v-if="subscribed" class="text-white text-sm font-medium">
          ✅ شكراً! تم تسجيل بريدك بنجاح
        </p>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'HomeView',

  data() {
    return {
      billingCycle: 'monthly',
      email: '',
      subscribed: false,

      avatars: [
        { letter: 'أ', color: '#3b82f6' },
        { letter: 'م', color: '#10b981' },
        { letter: 'س', color: '#f59e0b' },
        { letter: 'ن', color: '#8b5cf6' },
        { letter: 'ر', color: '#ef4444' },
      ],

      features: [
        {
          title: 'إدارة المواعيد',
          description: 'نظام متكامل لجدولة وإدارة مواعيد المرضى بكفاءة عالية',
          iconPath:
            'M6.75 3v2.25M17.25 3v2.25M3 18.75V7.5a2.25 2.25 0 012.25-2.25h13.5A2.25 2.25 0 0121 7.5v11.25m-18 0A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75m-18 0v-7.5A2.25 2.25 0 015.25 9h13.5A2.25 2.25 0 0121 11.25v7.5',
        },
        {
          title: 'ملفات المرضى',
          description: 'إدارة سجلات الملفات الطبية والتاريخ المرضي بشكل آمن',
          iconPath:
            'M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z',
        },
        {
          title: 'إدارة الفواتير',
          description: 'نظام محاسبي متكامل لإدارة الفواتير والمدفوعات بدقة',
          iconPath:
            'M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z',
        },
        {
          title: 'التقارير التحليلية',
          description: 'تقارير مالية وإحصائية تفصيلية لمتابعة أداء العيادة',
          iconPath:
            'M3 13.125C3 12.504 3.504 12 4.125 12h2.25c.621 0 1.125.504 1.125 1.125v6.75C7.5 20.496 6.996 21 6.375 21h-2.25A1.125 1.125 0 013 19.875v-6.75zM9.75 8.625c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125v11.25c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V8.625zM16.5 4.125c0-.621.504-1.125 1.125-1.125h2.25C20.496 3 21 3.504 21 4.125v15.75c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V4.125z',
        },
      ],

      plans: [
        {
          name: 'الأساسية',
          monthlyPrice: 250,
          yearlyPrice: 200,
          featured: false,
          features: ['حتى 100 مريض', 'طبيب واحد', 'إدارة المواعيد', 'الميزات الأساسية', 'دعم أولي'],
        },
        {
          name: 'الاحترافية',
          monthlyPrice: 800,
          yearlyPrice: 650,
          featured: true,
          features: [
            'حتى 500 مريض',
            'حتى 3 أطباء',
            'جميع ميزات الأساسية',
            'تقارير متقدمة',
            'الفواتير الإلكترونية',
            'دعم على مدار الساعة',
          ],
        },
        {
          name: 'المؤسسية',
          monthlyPrice: 1200,
          yearlyPrice: 950,
          featured: false,
          features: [
            'عدد غير محدود من الأطباء',
            'عدد غير محدود من المرضى',
            'جميع الحسابات المتقدمة',
            'تكامل مع أنظمة المستشفيات',
            'تقارير تفصيلية',
            'دعم مخصص',
          ],
        },
      ],

      testimonials: [
        {
          name: 'د/ أحمد محمد',
          specialty: 'طب أسنان',
          review:
            'المنصة غيرت طريقة إدارتي للعيادة بشكل كامل. سهولة الاستخدام والمتابعة لا مثيل لها.',
        },
        {
          name: 'د/ سارة علي',
          specialty: 'طب الأطفال',
          review: 'أفضل نظام لإدارة المواعيد جربته. دقيق، سريع وسهل الاستخدام. أنصح به بشدة.',
        },
        {
          name: 'د/ محمود حسن',
          specialty: 'طب عام',
          review: 'نظام احترافي يوفر وقتي ويساعدني في متابعة المرضى بدقة عالية. أنصح به لكل طبيب.',
        },
      ],

      faqs: [
        {
          question: 'كيف أبدأ في استخدام المنصة ؟',
          answer:
            'يمكنك البدء مباشرة بالتسجيل المجاني دون الحاجة لبطاقة ائتمانية. بعد التسجيل ستتمكن من إعداد عيادتك وإضافة مرضاك خلال دقائق.',
          open: false,
        },
        {
          question: 'هل البيانات آمنة ومحمية ؟',
          answer:
            'نعم، نستخدم أعلى معايير التشفير والحماية لضمان سلامة بياناتك وبيانات مرضاك. جميع البيانات مشفرة ومحفوظة على خوادم آمنة.',
          open: false,
        },
        {
          question: 'هل يمكن استخدام المنصة على الهاتف المحمول ؟',
          answer:
            'نعم، المنصة متوافقة مع جميع الأجهزة سواء الحاسوب أو الهاتف أو الجهاز اللوحي. يمكنك الوصول إليها من أي مكان وفي أي وقت.',
          open: false,
        },
        {
          question: 'ما هي طرق الدفع المتاحة ؟',
          answer:
            'نقبل الدفع عبر بطاقات الائتمان والخصم، وكذلك التحويل البنكي. جميع المدفوعات آمنة ومشفرة بالكامل.',
          open: false,
        },
        {
          question: 'هل يمكن إلغاء الاشتراك في أي وقت ؟',
          answer:
            'نعم، يمكنك إلغاء اشتراكك في أي وقت دون أي رسوم إضافية. ستتمكن من الاستمرار في استخدام المنصة حتى نهاية فترة الاشتراك المدفوعة.',
          open: false,
        },
      ],
    }
  },

  methods: {
    toggleFaq(index) {
      this.faqs[index].open = !this.faqs[index].open
    },

    subscribe() {
      if (this.email) {
        this.subscribed = true
        this.email = ''
        setTimeout(() => {
          this.subscribed = false
        }, 4000)
      }
    },
  },
}
</script>
