<template>
  <div class="page">
    <div class="bg">
      <div class="bg-stripe white"></div>
      <div class="bg-stripe blue"></div>
      <div class="bg-stripe red"></div>
    </div>

    <div class="container">
      <div class="logo-section">
        <div class="logo">
          <div class="logo-icon">Z</div>
          <span class="logo-text">Z-Банк</span>
        </div>
        <p class="tagline">Современные финансовые решения</p>
      </div>

      <div class="card">
        <h2 class="card-title">Вход в систему</h2>

        <transition-group name="fade" tag="div">
          <div v-for="(error, i) in errors" :key="i" class="error-msg">
            <span>⚠</span> {{ error }}
          </div>
        </transition-group>

        <form @submit.prevent="handleSubmit" novalidate>
          <div class="form-group">
            <label for="username">👤 Имя пользователя</label>
            <input
              id="username"
              v-model="form.username"
              type="text"
              placeholder="Введите имя пользователя"
              autocomplete="username"
              :class="{ 'input-error': fieldErrors.username }"
              @blur="validateField('username')"
            />
            <span v-if="fieldErrors.username" class="field-error">{{ fieldErrors.username }}</span>
          </div>

          <div class="form-group">
            <label for="password">🔒 Пароль</label>
            <div class="password-wrap">
              <input
                id="password"
                v-model="form.password"
                :type="showPassword ? 'text' : 'password'"
                placeholder="Введите пароль"
                autocomplete="current-password"
                :class="{ 'input-error': fieldErrors.password }"
                @blur="validateField('password')"
              />
              <button
                type="button"
                class="toggle-btn"
                @click="showPassword = !showPassword"
              >{{ showPassword ? '🙈' : '👁' }}</button>
            </div>
            <span v-if="fieldErrors.password" class="field-error">{{ fieldErrors.password }}</span>
          </div>

          <button type="submit" class="submit-btn" :disabled="isLoading">
            <span v-if="!isLoading">→ Войти в систему</span>
            <span v-else class="spinner"></span>
          </button>
        </form>

        <div class="divider"></div>

        <div class="links">
          <a href="landing_redirect.php" class="link-btn secondary">🏠 Главная</a>
          <a href="register.php" class="link-btn primary">📝 Создать аккаунт</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const form = reactive({ username: '', password: '' })
const errors = ref([])
const fieldErrors = reactive({ username: '', password: '' })
const showPassword = ref(false)
const isLoading = ref(false)

function validateField(field) {
  if (field === 'username') {
    if (!form.username.trim()) {
      fieldErrors.username = 'Имя пользователя обязательно.'
    } else if (!/^[a-zA-Z0-9_]{3,50}$/.test(form.username)) {
      fieldErrors.username = 'От 3 до 50 символов: буквы, цифры, подчёркивание.'
    } else {
      fieldErrors.username = ''
    }
  }
  if (field === 'password') {
    if (!form.password) {
      fieldErrors.password = 'Пароль обязателен.'
    } else if (form.password.length < 6) {
      fieldErrors.password = 'Минимум 6 символов.'
    } else {
      fieldErrors.password = ''
    }
  }
}

function validate() {
  validateField('username')
  validateField('password')
  return !fieldErrors.username && !fieldErrors.password
}

async function handleSubmit() {
  errors.value = []
  if (!validate()) return

  isLoading.value = true
  try {
    const formData = new FormData()
    formData.append('username', form.username)
    formData.append('password', form.password)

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

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Unbounded:wght@400;700;900&family=Golos+Text:wght@400;500;600&display=swap');

* { margin: 0; padding: 0; box-sizing: border-box; }

.page {
  font-family: 'Golos Text', sans-serif;
  min-height: 100vh;
  position: relative;
  overflow-x: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.bg { position: fixed; inset: 0; display: flex; flex-direction: column; z-index: 0; }
.bg-stripe { flex: 1; }
.bg-stripe.white { background: #f8f8f8; }
.bg-stripe.blue  { background: #0039a6; }
.bg-stripe.red   { background: #d52b1e; }

.container {
  position: relative; z-index: 1;
  width: 100%; max-width: 460px;
  padding: 24px 16px;
  display: flex; flex-direction: column; align-items: center; gap: 28px;
}

.logo-section { text-align: center; }
.logo { display: inline-flex; align-items: center; gap: 14px; margin-bottom: 10px; }

.logo-icon {
  width: 56px; height: 56px; border-radius: 50%;
  background: #ffdd2d; display: flex; align-items: center; justify-content: center;
  font-family: 'Unbounded', sans-serif; font-weight: 900; font-size: 26px; color: #1c1c1e;
  box-shadow: 0 6px 20px rgba(255,221,45,0.4);
}

.logo-text {
  font-family: 'Unbounded', sans-serif; font-weight: 900; font-size: 32px;
  color: #ffdd2d; letter-spacing: -0.5px;
}

.tagline { color: rgba(255,255,255,0.75); font-size: 14px; text-shadow: 0 1px 4px rgba(0,0,0,0.4); }

.card {
  background: rgba(28,28,30,0.88);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(255,255,255,0.1);
  border-radius: 20px;
  padding: 36px 32px; width: 100%;
  box-shadow: 0 12px 48px rgba(0,0,0,0.5);
  animation: slideUp 0.5s cubic-bezier(0.25,0.8,0.25,1);
}

@keyframes slideUp {
  from { opacity: 0; transform: translateY(28px); }
  to   { opacity: 1; transform: translateY(0); }
}

.card-title {
  font-family: 'Unbounded', sans-serif; font-size: 22px; font-weight: 700;
  color: #fff; text-align: center; margin-bottom: 28px;
}

.error-msg {
  background: rgba(255,59,48,0.12); border-left: 3px solid #ff3b30;
  color: #ff6b63; padding: 12px 16px; border-radius: 10px;
  margin-bottom: 14px; font-size: 14px; display: flex; align-items: center; gap: 8px;
}

form { display: flex; flex-direction: column; gap: 20px; }
.form-group { display: flex; flex-direction: column; gap: 6px; }

label { color: rgba(255,255,255,0.55); font-size: 13px; font-weight: 500; }

input {
  width: 100%; padding: 14px 18px;
  background: rgba(255,255,255,0.06); border: 1.5px solid rgba(255,255,255,0.1);
  border-radius: 12px; color: #fff; font-size: 15px; font-family: inherit;
  outline: none; transition: all 0.25s ease;
}
input::placeholder { color: rgba(255,255,255,0.3); }
input:focus {
  border-color: #ffdd2d; background: rgba(255,221,45,0.06);
  box-shadow: 0 0 0 3px rgba(255,221,45,0.12);
}
input.input-error { border-color: rgba(255,59,48,0.5); }
.field-error { color: #ff6b63; font-size: 12px; }

.password-wrap { position: relative; }
.password-wrap input { padding-right: 48px; }
.toggle-btn {
  position: absolute; right: 12px; top: 50%; transform: translateY(-50%);
  background: none; border: none; cursor: pointer; font-size: 16px; opacity: 0.6;
}
.toggle-btn:hover { opacity: 1; }

.submit-btn {
  margin-top: 6px; padding: 16px; background: #ffdd2d; color: #1c1c1e;
  border: none; border-radius: 12px; font-family: 'Unbounded', sans-serif;
  font-size: 14px; font-weight: 700; letter-spacing: 0.5px; cursor: pointer;
  transition: all 0.25s ease; display: flex; align-items: center; justify-content: center; min-height: 52px;
}
.submit-btn:hover:not(:disabled) {
  background: #fcc521; transform: translateY(-2px); box-shadow: 0 8px 24px rgba(255,221,45,0.4);
}
.submit-btn:disabled { opacity: 0.7; cursor: not-allowed; }

.spinner {
  width: 20px; height: 20px;
  border: 2px solid rgba(28,28,30,0.3); border-top-color: #1c1c1e;
  border-radius: 50%; animation: spin 0.7s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

.divider { border: none; border-top: 1px solid rgba(255,255,255,0.08); margin: 24px 0 20px; }
.links { display: flex; gap: 10px; }

.link-btn {
  flex: 1; text-align: center; text-decoration: none;
  padding: 12px; border-radius: 10px; font-size: 13px; font-weight: 600; transition: all 0.2s ease;
}
.link-btn.secondary {
  background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.1); color: rgba(255,255,255,0.7);
}
.link-btn.secondary:hover { background: rgba(255,255,255,0.1); color: #fff; }
.link-btn.primary {
  background: rgba(255,221,45,0.1); border: 1px solid rgba(255,221,45,0.25); color: #ffdd2d;
}
.link-btn.primary:hover { background: rgba(255,221,45,0.18); }

.fade-enter-active, .fade-leave-active { transition: opacity 0.3s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

@media (max-width: 480px) {
  .card { padding: 28px 20px; }
  .logo-text { font-size: 26px; }
  .card-title { font-size: 18px; }
  .links { flex-direction: column; }
}
</style>
