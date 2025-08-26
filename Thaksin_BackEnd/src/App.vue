<template>
  <div>
    <Navbar />
    <router-view />
  </div>
</template>

<script>
import Navbar from './pages/frontend/navbar.vue'
export default {
  components: { Navbar }
}
</script>
