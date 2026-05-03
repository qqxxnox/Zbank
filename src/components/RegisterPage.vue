<template>
  <div class="page">
    <div class="flag-pattern"></div>

    <div class="container">
      <div class="logo-section">
        <div class="logo">
          <div class="logo-icon">Z</div>
          <span class="logo-text">Z-Банк</span>
        </div>
        <p class="tagline">Начните свое финансовое будущее с нами</p>
      </div>

      <div class="progress-steps">
        <div class="step" :class="{ active: progressStep >= 1 }">
          <div class="step-circle">1</div>
          <div class="step-label">Данные</div>
        </div>
        <div class="step" :class="{ active: progressStep >= 2 }">
          <div class="step-circle">2</div>
          <div class="step-label">Контакты</div>
        </div>
        <div class="step" :class="{ active: progressStep >= 3 }">
          <div class="step-circle">3</div>
          <div class="step-label">Аккаунт</div>
        </div>
      </div>

      <div class="card">
        <div class="card-top-bar"></div>
        <h2 class="card-title">Создание аккаунта</h2>

        <transition-group name="fade" tag="div">
          <div v-for="(error, i) in errors" :key="i" class="error-msg">
            <span>⚠️</span> {{ error }}
          </div>
        </transition-group>

        <form @submit.prevent="handleSubmit" novalidate>
          <div class="form-grid">
            <div class="form-group">
              <label for="first_name">👤 Имя <span class="req">*</span></label>
              <input
                id="first_name"
                v-model="form.first_name"
                type="text"
                placeholder="Введите ваше имя"
                :class="{ 'input-error': fieldErrors.first_name }"
                @blur="validateField('first_name')"
                @input="updateProgress"
              />
              <span v-if="fieldErrors.first_name" class="field-error">{{
                fieldErrors.first_name
              }}</span>
            </div>

            <div class="form-group">
              <label for="last_name">📋 Фамилия <span class="req">*</span></label>
              <input
                id="last_name"
                v-model="form.last_name"
                type="text"
                placeholder="Введите вашу фамилию"
                :class="{ 'input-error': fieldErrors.last_name }"
                @blur="validateField('last_name')"
                @input="updateProgress"
              />
              <span v-if="fieldErrors.last_name" class="field-error">{{
                fieldErrors.last_name
              }}</span>
            </div>

            <div class="form-group">
              <label for="patronymic">✍️ Отчество</label>
              <input
                id="patronymic"
                v-model="form.patronymic"
                type="text"
                placeholder="Введите отчество (если есть)"
              />
            </div>

            <div class="form-group">
              <label for="username">🔑 Имя аккаунта <span class="req">*</span></label>
              <input
                id="username"
                v-model="form.username"
                type="text"
                placeholder="Придумайте имя пользователя"
                :class="{ 'input-error': fieldErrors.username }"
                @blur="validateField('username')"
                @input="updateProgress"
              />
              <span v-if="fieldErrors.username" class="field-error">{{
                fieldErrors.username
              }}</span>
            </div>

            <div class="form-group full-width">
              <label for="email">📧 Email <span class="req">*</span></label>
              <input
                id="email"
                v-model="form.email"
                type="email"
                placeholder="example@domain.com"
                :class="{ 'input-error': fieldErrors.email }"
                @blur="validateField('email')"
                @input="updateProgress"
              />
              <span v-if="fieldErrors.email" class="field-error">{{ fieldErrors.email }}</span>
            </div>

            <div class="form-group full-width">
              <label for="phone">📱 Телефон <span class="req">*</span></label>
              <input
                id="phone"
                v-model="form.phone"
                type="tel"
                placeholder="+7XXXXXXXXXXX"
                :class="{ 'input-error': fieldErrors.phone }"
                @blur="validateField('phone')"
                @input="updateProgress"
              />
              <span v-if="fieldErrors.phone" class="field-error">{{ fieldErrors.phone }}</span>
            </div>

            <div class="form-group full-width">
              <label for="password">🔒 Пароль <span class="req">*</span></label>
              <div class="password-wrap">
                <input
                  id="password"
                  v-model="form.password"
                  :type="showPassword ? 'text' : 'password'"
                  placeholder="Придумайте надежный пароль"
                  :class="{ 'input-error': fieldErrors.password }"
                  @blur="validateField('password')"
                  @input="updateProgress"
                />
                <button type="button" class="toggle-btn" @click="showPassword = !showPassword">
                  {{ showPassword ? '🙈' : '👁' }}
                </button>
              </div>
              <span v-if="fieldErrors.password" class="field-error">{{
                fieldErrors.password
              }}</span>
              <div class="strength-wrap">
                <div
                  class="strength-bar"
                  :style="{ width: strengthWidth, background: strengthColor }"
                ></div>
              </div>
              <span class="strength-label" :style="{ color: strengthColor }">{{
                strengthLabel
              }}</span>
            </div>
          </div>

          <button type="submit" class="submit-btn" :disabled="isLoading">
            <span v-if="!isLoading">Создать аккаунт →</span>
            <span v-else class="spinner"></span>
          </button>
        </form>

        <div class="divider"></div>
        <div class="links">
          <a href="login.php" class="link-btn secondary">← Уже есть аккаунт? Войти</a>
          <a href="../landing/Landing-bank.php" class="link-btn primary">🏠 Главная</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'

const form = reactive({
  first_name: '',
  last_name: '',
  patronymic: '',
  username: '',
  email: '',
  phone: '',
  password: '',
})

const errors = ref([])
const fieldErrors = reactive({
  first_name: '',
  last_name: '',
  username: '',
  email: '',
  phone: '',
  password: '',
})
const showPassword = ref(false)
const isLoading = ref(false)
const progressStep = ref(1)

// Password strength
const strengthWidth = computed(() => {
  const p = form.password
  if (!p) return '0%'
  let score = 0
  if (p.length >= 6) score++
  if (p.length >= 10) score++
  if (/[A-Z]/.test(p)) score++
  if (/[0-9]/.test(p)) score++
  if (/[^A-Za-z0-9]/.test(p)) score++
  return (score / 5) * 100 + '%'
})

const strengthColor = computed(() => {
  const p = form.password
  if (!p) return 'transparent'
  let score = 0
  if (p.length >= 6) score++
  if (p.length >= 10) score++
  if (/[A-Z]/.test(p)) score++
  if (/[0-9]/.test(p)) score++
  if (/[^A-Za-z0-9]/.test(p)) score++
  if (score <= 1) return '#ff3b30'
  if (score <= 3) return '#ffdd2d'
  return '#34c759'
})

const strengthLabel = computed(() => {
  const p = form.password
  if (!p) return ''
  let score = 0
  if (p.length >= 6) score++
  if (p.length >= 10) score++
  if (/[A-Z]/.test(p)) score++
  if (/[0-9]/.test(p)) score++
  if (/[^A-Za-z0-9]/.test(p)) score++
  if (score <= 1) return 'Слабый пароль'
  if (score <= 3) return 'Средний пароль'
  return 'Надёжный пароль'
})

function updateProgress() {
  const step1 = form.first_name && form.last_name
  const step2 = form.email && form.phone
  const step3 = form.username && form.password
  if (step3 && step2 && step1) progressStep.value = 3
  else if (step2 && step1) progressStep.value = 2
  else if (step1) progressStep.value = 1
  else progressStep.value = 1
}

function validateField(field) {
  const rules = {
    first_name: () => (!form.first_name.trim() ? 'Имя обязательно.' : ''),
    last_name: () => (!form.last_name.trim() ? 'Фамилия обязательна.' : ''),
    username: () => {
      if (!form.username.trim()) return 'Имя пользователя обязательно.'
      if (!/^[a-zA-Z0-9_]{3,50}$/.test(form.username))
        return 'От 3 до 50 символов: буквы, цифры, подчёркивание.'
      return ''
    },
    email: () => {
      if (!form.email.trim()) return 'Email обязателен.'
      if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) return 'Введите корректный email.'
      return ''
    },
    phone: () => {
      if (!form.phone.trim()) return 'Телефон обязателен.'
      if (!/^\+7\d{10}$/.test(form.phone)) return 'Формат: +7XXXXXXXXXXX'
      return ''
    },
    password: () => {
      if (!form.password) return 'Пароль обязателен.'
      if (form.password.length < 6) return 'Минимум 6 символов.'
      return ''
    },
  }
  if (rules[field]) fieldErrors[field] = rules[field]()
}

function validate() {
  Object.keys(fieldErrors).forEach((f) => validateField(f))
  return Object.values(fieldErrors).every((e) => !e)
}

async function handleSubmit() {
  errors.value = []
  if (!validate()) return

  isLoading.value = true
  try {
    const formData = new FormData()
    Object.entries(form).forEach(([k, v]) => formData.append(k, v))

    const response = await fetch(window.location.href, {
      method: 'POST',
      body: formData,
    })

    if (response.redirected) {
      window.location.href = response.url
      return
    }

    const html = await response.text()
    const matches = html.match(/class="error"[^>]*>(.*?)<\/div>/gs)
    if (matches) {
      errors.value = matches.map((m) => m.replace(/<[^>]+>/g, '').trim())
    }
  } catch {
    errors.value = ['Ошибка соединения. Попробуйте позже.']
  } finally {
    isLoading.value = false
  }
}
</script>
<style>
html,
body {
  inset: 0;
  margin: 0;
  padding: 0;
}
</style>
<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Unbounded:wght@400;700;900&family=Golos+Text:wght@400;500;600&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.page {
  font-family: 'Golos Text', sans-serif;
  min-height: 100vh;
  background: #1c1c1e;
  position: relative;
  overflow-x: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.flag-pattern {
  position: fixed;
  inset: 0;
  z-index: 0;
  opacity: 0.06;
  background-image: repeating-linear-gradient(
    90deg,
    transparent,
    transparent 33.33%,
    #ffffff 33.33%,
    #ffffff 66.66%,
    #0039a6 66.66%,
    #0039a6 100%
  );
  background-size: 300% 100%;
  animation: flagWave 20s infinite linear;
  pointer-events: none;
}
@keyframes flagWave {
  0% {
    background-position: 0% 0%;
  }
  100% {
    background-position: 300% 0%;
  }
}

.container {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 640px;
  padding: 32px 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 24px;
}

/* Logo */
.logo-section {
  text-align: center;
}
.logo {
  display: inline-flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 10px;
}

.logo-icon {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: #ffdd2d;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Unbounded', sans-serif;
  font-weight: 900;
  font-size: 28px;
  color: #1c1c1e;
  box-shadow: 0 8px 24px rgba(255, 221, 45, 0.4);
  animation: pulse 3s infinite alternate;
}
@keyframes pulse {
  from {
    transform: scale(1);
    box-shadow: 0 8px 24px rgba(255, 221, 45, 0.4);
  }
  to {
    transform: scale(1.05);
    box-shadow: 0 12px 36px rgba(255, 221, 45, 0.6);
  }
}

.logo-text {
  font-family: 'Unbounded', sans-serif;
  font-weight: 900;
  font-size: 36px;
  color: #ffdd2d;
  letter-spacing: -0.5px;
}

.tagline {
  color: rgba(255, 255, 255, 0.5);
  font-size: 15px;
}

/* Progress */
.progress-steps {
  display: flex;
  justify-content: space-between;
  width: 100%;
  max-width: 360px;
  position: relative;
}
.progress-steps::before {
  content: '';
  position: absolute;
  top: 15px;
  left: 10%;
  right: 10%;
  height: 2px;
  background: rgba(255, 255, 255, 0.1);
  z-index: 1;
}
.step {
  position: relative;
  z-index: 2;
  text-align: center;
  width: 30%;
}
.step-circle {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 8px;
  font-weight: 700;
  font-size: 14px;
  color: rgba(255, 255, 255, 0.4);
  transition: all 0.3s ease;
}
.step.active .step-circle {
  background: #ffdd2d;
  color: #1c1c1e;
}
.step-label {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.4);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}
.step.active .step-label {
  color: #ffdd2d;
  font-weight: 600;
}

/* Card */
.card {
  background: rgba(44, 44, 46, 0.95);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 24px;
  padding: 44px 40px;
  width: 100%;
  box-shadow: 0 12px 48px rgba(0, 0, 0, 0.5);
  animation: slideUp 0.7s cubic-bezier(0.25, 0.8, 0.25, 1);
  position: relative;
  overflow: hidden;
}
@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(40px) scale(0.97);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.card-top-bar {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #ffffff 33%, #0039a6 33% 66%, #d52b1e 66%);
}

.card-title {
  font-family: 'Unbounded', sans-serif;
  font-size: 24px;
  font-weight: 700;
  color: #fff;
  text-align: center;
  margin-bottom: 32px;
}

/* Errors */
.error-msg {
  background: rgba(255, 59, 48, 0.12);
  border-left: 3px solid #ff3b30;
  color: #ff6b63;
  padding: 14px 18px;
  border-radius: 10px;
  margin-bottom: 16px;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 10px;
}

/* Form grid */
.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}
.full-width {
  grid-column: 1 / -1;
}
.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

label {
  color: rgba(255, 255, 255, 0.5);
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}
.req {
  color: #ff3b30;
}

input {
  width: 100%;
  padding: 14px 18px;
  background: rgba(255, 255, 255, 0.06);
  border: 1.5px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  color: #fff;
  font-size: 15px;
  font-family: inherit;
  outline: none;
  transition: all 0.25s ease;
}
input::placeholder {
  color: rgba(255, 255, 255, 0.25);
}
input:hover {
  border-color: rgba(255, 255, 255, 0.25);
  background: rgba(255, 255, 255, 0.09);
}
input:focus {
  border-color: #ffdd2d;
  background: rgba(255, 221, 45, 0.06);
  box-shadow: 0 0 0 3px rgba(255, 221, 45, 0.12);
  transform: translateY(-1px);
}
input.input-error {
  border-color: rgba(255, 59, 48, 0.5);
}
.field-error {
  color: #ff6b63;
  font-size: 12px;
}

.password-wrap {
  position: relative;
}
.password-wrap input {
  padding-right: 48px;
}
.toggle-btn {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  font-size: 16px;
  opacity: 0.5;
}
.toggle-btn:hover {
  opacity: 1;
}

.strength-wrap {
  height: 4px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 2px;
  margin-top: 8px;
  overflow: hidden;
}
.strength-bar {
  height: 100%;
  transition:
    width 0.3s ease,
    background 0.3s ease;
  border-radius: 2px;
}
.strength-label {
  font-size: 12px;
  margin-top: 4px;
}

/* Submit */
.submit-btn {
  width: 100%;
  margin-top: 28px;
  padding: 18px;
  background: #ffdd2d;
  color: #1c1c1e;
  border: none;
  border-radius: 12px;
  font-family: 'Unbounded', sans-serif;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 0.5px;
  cursor: pointer;
  transition: all 0.25s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 56px;
  position: relative;
  overflow: hidden;
}
.submit-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s ease;
}
.submit-btn:hover:not(:disabled) {
  background: #fcc521;
  transform: translateY(-3px);
  box-shadow: 0 10px 28px rgba(255, 221, 45, 0.45);
}
.submit-btn:hover::before {
  left: 100%;
}
.submit-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.spinner {
  width: 22px;
  height: 22px;
  border: 2px solid rgba(28, 28, 30, 0.3);
  border-top-color: #1c1c1e;
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
}
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.divider {
  border: none;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  margin: 24px 0 20px;
}
.links {
  display: flex;
  gap: 10px;
}

.link-btn {
  flex: 1;
  text-align: center;
  text-decoration: none;
  padding: 12px;
  border-radius: 10px;
  font-size: 13px;
  font-weight: 600;
  transition: all 0.2s ease;
}
.link-btn.secondary {
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: rgba(255, 255, 255, 0.7);
}
.link-btn.secondary:hover {
  background: rgba(255, 255, 255, 0.1);
  color: #fff;
}
.link-btn.primary {
  background: rgba(255, 221, 45, 0.1);
  border: 1px solid rgba(255, 221, 45, 0.25);
  color: #ffdd2d;
}
.link-btn.primary:hover {
  background: rgba(255, 221, 45, 0.18);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@media (max-width: 600px) {
  .card {
    padding: 32px 20px;
  }
  .form-grid {
    grid-template-columns: 1fr;
  }
  .full-width {
    grid-column: 1;
  }
  .logo-text {
    font-size: 28px;
  }
  .links {
    flex-direction: column;
  }
}
</style>
