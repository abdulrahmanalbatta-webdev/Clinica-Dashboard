<script>
import NavMenu from './components/NavMenu.vue'
import FooterSection from './components/FooterSection.vue'

export default {
  components: {
    NavMenu,
    FooterSection,
  },
}
</script>

<template>
  <NavMenu />
  <RouterView />
  <FooterSection />
</template>
