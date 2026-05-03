<script setup>
import LandingPage from '@/components/LandingPage.vue'
import LoginPage from '@/components/LoginPage.vue'
import RegisterPage from '@/components/RegisterPage.vue'

const path = window.location.pathname

const page = path.includes('register') ? 'register' : path.includes('login') ? 'login' : 'landing'
</script>

<template>
  <RegisterPage v-if="page === 'register'" />
  <LoginPage v-else-if="page === 'login'" />
  <LandingPage v-else />
</template>

<style scoped></style>
