<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const user = ref(null)

// ─── Подписки ───
const subscriptions = [
  {
    key: 'basic',
    name: 'Базовый',
    icon: '🌟',
    price: 'Бесплатно',
    features: ['Базовые переводы', '1 карта', 'Лимит 50к/день'],
    color: '#8e8e93',
    featured: false,
  },
  {
    key: 'zovchik',
    name: 'Зовчик',
    icon: '🎵',
    price: '299 ₽/мес',
    features: ['Приоритетные переводы', '3 карты', 'Кешбэк 3%', 'Лимит 200к/день'],
    color: '#34c759',
    featured: false,
  },
  {
    key: 'matviiko',
    name: 'Матвийко',
    icon: '🚀',
    price: '799 ₽/мес',
    features: ['Мгновенные переводы', '5 карт', 'Кешбэк 7%', 'Лимит 1М/день', 'Страхование'],
    color: '#007aff',
    featured: false,
  },
  {
    key: 'wagnerbro',
    name: 'ВагнерБро',
    icon: '👑',
    price: '1499 ₽/мес',
    features: [
      'Экспресс-переводы',
      'Неограниченно карт',
      'Кешбэк 15%',
      'Без лимитов',
      'Премиум-поддержка 24/7',
      'VIP-услуги',
    ],
    color: '#ff9500',
    featured: true,
  },
]

const currentSub = (key) => user.value && user.value.subscription_status?.toLowerCase() === key

const subData = () => {
  const key = user.value?.subscription_status?.toLowerCase()
  return subscriptions.find((s) => s.key === key) || subscriptions[0]
}

const userInitials = () => {
  if (!user.value) return ''
  const f = user.value.first_name?.[0] || ''
  const l = user.value.last_name?.[0] || ''
  return f + l || user.value.username?.slice(0, 2).toUpperCase() || '?'
}

const formatBalance = (n) =>
  n
    .toFixed(2)
    .replace(/\B(?=(\d{3})+(?!\d))/g, '\u00a0')
    .replace('.', ',')

// ─── UI ───
const showDropdown = ref(false)
const showScrollTop = ref(false)

const toggleDropdown = () => (showDropdown.value = !showDropdown.value)

const handleScroll = () => {
  showScrollTop.value = window.pageYOffset > 300
}

const scrollToTop = () => window.scrollTo({ top: 0, behavior: 'smooth' })

const scrollTo = (id) => {
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' })
  showDropdown.value = false
}

const logout = () => {
  user.value = null
  showDropdown.value = false
}

// ─── Intersection observer для анимаций ───
let observer = null

onMounted(() => {
  window.addEventListener('scroll', handleScroll)

  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) {
          e.target.classList.add('visible')
          observer.unobserve(e.target)
        }
      })
    },
    { threshold: 0.1 },
  )

  document.querySelectorAll('.fade-in').forEach((el) => observer.observe(el))
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  observer?.disconnect()
})
</script>

<template>
  <div class="page">
    <!-- ─── Шапка ─── -->
    <header class="header">
      <div class="header-container">
        <a href="#" class="logo" @click.prevent="scrollTo('hero')">
          <div class="logo-icon">Z</div>
          <div class="logo-text">Z-Банк</div>
        </a>

        <nav class="nav-menu">
          <a href="#cards" class="nav-link" @click.prevent="scrollTo('cards')">Карты</a>
          <a href="#subscriptions" class="nav-link" @click.prevent="scrollTo('subscriptions')"
            >Подписки</a
          >
          <a href="#services" class="nav-link" @click.prevent="scrollTo('services')">Услуги</a>
          <a href="#contacts" class="nav-link" @click.prevent="scrollTo('contacts')">Контакты</a>
        </nav>

        <div class="header-actions">
          <!-- Авторизованный пользователь -->
          <div v-if="user" class="user-menu" @click="toggleDropdown">
            <div class="user-profile">
              <div
                class="user-avatar"
                :style="user.is_admin ? 'background: linear-gradient(45deg,#ffdd2d,#ff9900)' : ''"
              >
                {{ userInitials() }}
              </div>
              <div class="user-name">
                {{ user.first_name || user.username }}
                <span v-if="user.is_admin" class="admin-badge">ADMIN</span>
              </div>
            </div>

            <Transition name="dropdown">
              <div v-if="showDropdown" class="user-dropdown" @click.stop>
                <div class="user-dropdown-header">
                  <div class="user-dropdown-info">
                    <div>
                      <span>Имя:</span>
                      <span>{{ user.first_name }} {{ user.last_name }}</span>
                    </div>
                    <div>
                      <span>Email:</span>
                      <span>{{ user.email }}</span>
                    </div>
                    <div>
                      <span>Баланс:</span>
                      <span class="balance-value">{{ formatBalance(user.balance) }} ₽</span>
                    </div>
                    <div>
                      <span>Подписка:</span>
                      <span class="current-subscription">
                        {{ subData().icon }} {{ subData().name }}
                      </span>
                    </div>
                  </div>
                </div>
                <ul class="user-dropdown-menu">
                  <li>
                    <a href="/dashboard"><i class="fas fa-user-circle"></i> Личный кабинет</a>
                  </li>
                  <li>
                    <a href="#cards" @click.prevent="scrollTo('cards')"
                      ><i class="fas fa-credit-card"></i> Оформить карту</a
                    >
                  </li>
                  <li>
                    <a href="/subscribe"><i class="fas fa-crown"></i> Управление подпиской</a>
                  </li>
                  <template v-if="user.is_admin">
                    <li class="separator-item">
                      <a href="/admin/operations"
                        ><i class="fas fa-exchange-alt"></i> История операций</a
                      >
                    </li>
                    <li>
                      <a href="/admin" class="admin-link"
                        ><i class="fas fa-crown"></i> Панель администратора</a
                      >
                    </li>
                  </template>
                  <li>
                    <a href="#" @click.prevent="logout"
                      ><i class="fas fa-sign-out-alt"></i> Выйти</a
                    >
                  </li>
                </ul>
              </div>
            </Transition>
          </div>

          <!-- Гость -->
          <template v-else>
            <a href="/login" class="btn-login">Войти</a>
            <a href="/register" class="btn-open-account">Открыть счёт</a>
          </template>
        </div>
      </div>
    </header>

    <!-- ─── Герой ─── -->
    <section id="hero" class="hero">
      <div class="hero-container">
        <div class="hero-content fade-in">
          <h1 class="hero-title">
            <template v-if="user">
              Добро пожаловать,
              <span>{{ user.first_name || user.username }} {{ user.last_name || '' }}!</span>
            </template>
            <template v-else> Современный банк для <span>Иркутской области</span> </template>
          </h1>

          <p v-if="!user" class="hero-subtitle">
            Быстрые переводы, выгодные карты и удобный онлайн-банк. Присоединяйтесь к тысячам
            довольных клиентов по всей Сибири.
          </p>

          <div class="hero-buttons">
            <a v-if="user" href="/dashboard" class="btn-open-account btn-hero">
              <i class="fas fa-user-circle"></i> Перейти в личный кабинет
            </a>
            <a v-else href="/register" class="btn-open-account btn-hero">Стать клиентом</a>
          </div>

          <div class="hero-features">
            <div class="hero-feature fade-in delay-1">
              <div class="feature-icon"><i class="fas fa-bolt"></i></div>
              <div class="feature-text">Мгновенные переводы</div>
            </div>
            <div class="hero-feature fade-in delay-2">
              <div class="feature-icon"><i class="fas fa-shield-alt"></i></div>
              <div class="feature-text">Высокая безопасность</div>
            </div>
            <div class="hero-feature fade-in delay-3">
              <div class="feature-icon"><i class="fas fa-percentage"></i></div>
              <div class="feature-text">Выгодные проценты</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ─── Карты ─── -->
    <section id="cards" class="cards-section">
      <div class="section-container">
        <div class="section-header fade-in">
          <h2 class="section-title">
            {{ user ? 'Ваши возможности' : 'Выберите свою карту' }}
          </h2>
          <p class="section-subtitle">
            <template v-if="user">
              Используйте все преимущества вашего статуса {{ subData().name }}
            </template>
            <template v-else> Оформите карту онлайн за 5 минут и получите кешбэк до 30% </template>
          </p>
        </div>

        <div class="cards-grid">
          <div class="card-item fade-in delay-1">
            <div class="card-icon"><i class="fas fa-credit-card"></i></div>
            <h3 class="card-title">Дебетовая карта Z-Банк</h3>
            <p class="card-description">
              Основная карта для повседневных платежей с кешбэком за покупки
            </p>
            <ul class="card-features">
              <li><i class="fas fa-check"></i> Кешбэк до 10% в любимых категориях</li>
              <li><i class="fas fa-check"></i> Бесплатное обслуживание</li>
              <li><i class="fas fa-check"></i> Бесплатные переводы между клиентами</li>
              <li><i class="fas fa-check"></i> Снятие наличных без комиссии</li>
            </ul>
            <a :href="user ? '/order-card?type=debit' : '/register'" class="btn-card"
              >Оформить карту</a
            >
          </div>

          <div class="card-item fade-in delay-2">
            <div class="card-icon"><i class="fas fa-money-bill-wave"></i></div>
            <h3 class="card-title">Кредитная карта «Премиум»</h3>
            <p class="card-description">Повышенный кредитный лимит и льготный период до 120 дней</p>
            <ul class="card-features">
              <li><i class="fas fa-check"></i> Кредитный лимит до 1 000 000 ₽</li>
              <li><i class="fas fa-check"></i> Льготный период 120 дней</li>
              <li><i class="fas fa-check"></i> Кешбэк до 15% на все покупки</li>
              <li><i class="fas fa-check"></i> Бесплатное страхование путешествий</li>
            </ul>
            <a :href="user ? '/order-card?type=credit' : '/register'" class="btn-card"
              >Оформить карту</a
            >
          </div>

          <div class="card-item fade-in delay-3">
            <div class="card-icon"><i class="fas fa-university"></i></div>
            <h3 class="card-title">Молодёжная карта</h3>
            <p class="card-description">
              Специальное предложение для студентов и молодых специалистов
            </p>
            <ul class="card-features">
              <li><i class="fas fa-check"></i> Бесплатное обслуживание для студентов</li>
              <li><i class="fas fa-check"></i> Повышенный кешбэк в кафе и кино</li>
              <li><i class="fas fa-check"></i> Скидки у партнёров до 30%</li>
              <li><i class="fas fa-check"></i> Бесплатные онлайн-курсы</li>
            </ul>
            <a :href="user ? '/order-card?type=youth' : '/register'" class="btn-card"
              >Оформить карту</a
            >
          </div>
        </div>
      </div>
    </section>

    <!-- ─── Подписки ─── -->
    <section id="subscriptions" class="subscriptions-section">
      <div class="section-container">
        <div class="section-header fade-in">
          <h2 class="section-title">Тарифные планы</h2>
          <p class="section-subtitle">
            <template v-if="user">
              Ваша текущая подписка:
              <span class="highlight">{{ subData().icon }} {{ subData().name }}</span>
            </template>
            <template v-else>Выберите подходящий тариф для максимальной выгоды</template>
          </p>
        </div>

        <div class="subscriptions-grid">
          <div
            v-for="sub in subscriptions"
            :key="sub.key"
            class="subscription-card fade-in delay-1"
            :class="{ featured: sub.featured }"
          >
            <div v-if="currentSub(sub.key)" class="current-badge">Текущая</div>

            <div class="subscription-header">
              <div class="subscription-icon">{{ sub.icon }}</div>
              <h3 class="subscription-name">{{ sub.name }}</h3>
              <div class="subscription-price">{{ sub.price }}</div>
            </div>

            <ul class="subscription-features">
              <li v-for="f in sub.features" :key="f"><i class="fas fa-check"></i> {{ f }}</li>
            </ul>

            <template v-if="user">
              <button v-if="currentSub(sub.key)" class="btn-subscribe btn-disabled" disabled>
                <i class="fas fa-check-circle"></i> Активна
              </button>
              <a v-else :href="`/subscribe?plan=${sub.key}`" class="btn-subscribe">
                <i class="fas fa-crown"></i>
                {{ sub.key === 'wagnerbro' ? 'Выбрать премиум' : 'Выбрать тариф' }}
              </a>
            </template>
            <template v-else>
              <a href="/register" class="btn-subscribe">
                <i class="fas fa-user-plus"></i> Зарегистрироваться
              </a>
            </template>
          </div>
        </div>

        <div v-if="user" class="sub-manage fade-in">
          <a href="/subscribe" class="btn-dashboard">
            <i class="fas fa-cog"></i> Управление подпиской
          </a>
        </div>
      </div>
    </section>

    <!-- ─── Услуги ─── -->
    <section id="services" class="services-section">
      <div class="section-container">
        <div class="section-header fade-in">
          <h2 class="section-title">Банковские услуги</h2>
          <p class="section-subtitle">
            Полный спектр финансовых услуг для жителей Иркутской области
          </p>
        </div>

        <div class="services-grid">
          <div class="service-item fade-in delay-1">
            <div class="service-icon"><i class="fas fa-exchange-alt"></i></div>
            <h3 class="service-title">Мгновенные переводы</h3>
            <p class="service-description">
              Переводите деньги между клиентами Z-Банка мгновенно и без комиссии. Доступно 24/7 в
              мобильном приложении.
            </p>
          </div>
          <div class="service-item fade-in delay-2">
            <div class="service-icon"><i class="fas fa-money-check-alt"></i></div>
            <h3 class="service-title">Снятие наличных</h3>
            <p class="service-description">
              Снимайте наличные без комиссии в любом банкомате сети Z-Банк по всей Иркутской
              области.
            </p>
          </div>
          <div class="service-item fade-in delay-3">
            <div class="service-icon"><i class="fas fa-mobile-alt"></i></div>
            <h3 class="service-title">Онлайн-банкинг</h3>
            <p class="service-description">
              Управляйте своими финансами через удобное мобильное приложение и личный кабинет на
              сайте.
            </p>
          </div>
          <div class="service-item fade-in delay-1">
            <div class="service-icon"><i class="fas fa-piggy-bank"></i></div>
            <h3 class="service-title">Накопительные счета</h3>
            <p class="service-description">
              Откройте накопительный счет под выгодный процент и копите на свои цели без
              ограничений.
            </p>
          </div>
          <div class="service-item fade-in delay-2">
            <div class="service-icon"><i class="fas fa-hand-holding-usd"></i></div>
            <h3 class="service-title">Кредиты наличными</h3>
            <p class="service-description">
              Получите кредит наличными на любые цели по выгодной ставке. Решение за 15 минут.
            </p>
          </div>
          <div class="service-item fade-in delay-3">
            <div class="service-icon"><i class="fas fa-home"></i></div>
            <h3 class="service-title">Ипотека</h3>
            <p class="service-description">
              Ипотечные программы для покупки жилья в Иркутске и области. Первоначальный взнос от
              10%.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- ─── Футер ─── -->
    <footer id="contacts" class="footer">
      <div class="footer-container">
        <div class="footer-grid">
          <div class="footer-column">
            <h3>Z-Банк</h3>
            <p class="footer-desc">
              Современный банк для жителей Иркутской области. Финансовые услуги для каждого.
            </p>
            <div class="contact-info">
              <div class="contact-item">
                <i class="fas fa-phone"></i><span>8 (3952) 20-30-40</span>
              </div>
              <div class="contact-item">
                <i class="fas fa-envelope"></i><span>info@zbank.ru</span>
              </div>
              <div class="contact-item">
                <i class="fas fa-map-marker-alt"></i><span>Иркутск, ул. Ленина, 15</span>
              </div>
            </div>
          </div>

          <div class="footer-column">
            <h3>Услуги</h3>
            <ul class="footer-links">
              <li><a href="#cards" @click.prevent="scrollTo('cards')">Дебетовые карты</a></li>
              <li><a href="#cards" @click.prevent="scrollTo('cards')">Кредитные карты</a></li>
              <li>
                <a href="#subscriptions" @click.prevent="scrollTo('subscriptions')"
                  >Тарифные планы</a
                >
              </li>
              <li>
                <a href="#services" @click.prevent="scrollTo('services')">Кредиты наличными</a>
              </li>
              <li><a href="#services" @click.prevent="scrollTo('services')">Ипотека</a></li>
              <li><a href="#services" @click.prevent="scrollTo('services')">Переводы</a></li>
            </ul>
          </div>

          <div class="footer-column">
            <h3>Филиалы в Иркутской области</h3>
            <div class="cities-grid">
              <div
                v-for="city in [
                  'Иркутск',
                  'Ангарск',
                  'Братск',
                  'Усолье-Сибирское',
                  'Усть-Илимск',
                  'Черемхово',
                  'Шелехов',
                  'Тайшет',
                  'Саянск',
                  'Зима',
                ]"
                :key="city"
                class="city-item"
              >
                {{ city }}
              </div>
            </div>
          </div>

          <div class="footer-column">
            <h3>О банке</h3>
            <ul class="footer-links">
              <li><a href="#">О нас</a></li>
              <li><a href="#">Вакансии</a></li>
              <li><a href="#">Новости</a></li>
              <li><a href="#">Реквизиты</a></li>
              <li><a href="#">Документы</a></li>
              <li>
                <a href="#contacts" @click.prevent="scrollTo('contacts')">Контакты для СМИ</a>
              </li>
            </ul>
          </div>
        </div>

        <div class="footer-bottom">
          <p>© 2023 Z-Банк. Все права защищены. Лицензия ЦБ РФ № 1234 от 01.01.2023</p>
          <p class="footer-addr">Иркутская область, ул. Ленина, 15, Иркутск, 664000</p>
          <p v-if="user" class="footer-user">
            Вы вошли как: {{ user.username }} | Подписка:
            <span>{{ subData().icon }} {{ subData().name }}</span>
          </p>
        </div>
      </div>
    </footer>

    <!-- ─── Кнопка наверх ─── -->
    <Transition name="fade">
      <button v-if="showScrollTop" class="scroll-to-top" @click="scrollToTop">
        <i class="fas fa-chevron-up"></i>
      </button>
    </Transition>
  </div>
</template>

<style scoped>
/* ── Переменные ── */
:root {
  --black: #1c1c1e;
  --dark: #2c2c2e;
  --yellow: #ffdd2d;
  --yellow-hover: #fcc521;
  --text: #ffffff;
  --text-sec: #8e8e93;
  --card-bg: rgba(44, 44, 46, 0.95);
  --success: #34c759;
  --blue: #007aff;
  --border: rgba(255, 255, 255, 0.1);
  --gradient: linear-gradient(135deg, #1c1c1e 0%, #2c2c2e 100%);
  --yellow-grad: linear-gradient(45deg, #ffdd2d, #ffcc00);
  --r-sm: 12px;
  --r-md: 16px;
  --r-lg: 20px;
  --shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
  --transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.page {
  font-family:
    -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  color: var(--text);
  line-height: 1.6;
  background: var(--gradient);
  overflow-x: hidden;
}

/* ── Шапка ── */
.header {
  background: rgba(28, 28, 30, 0.95);
  backdrop-filter: blur(10px);
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  border-bottom: 1px solid var(--border);
  padding: 15px 0;
}

.header-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
}

.logo-icon {
  width: 42px;
  height: 42px;
  background: var(--yellow);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 900;
  color: var(--black);
  font-size: 22px;
}

.logo-text {
  font-size: 24px;
  font-weight: 700;
  background: var(--yellow-grad);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.nav-menu {
  display: flex;
  gap: 30px;
}

.nav-link {
  color: var(--text);
  text-decoration: none;
  font-weight: 500;
  font-size: 16px;
  transition: var(--transition);
  position: relative;
  padding: 5px 0;
}

.nav-link:hover {
  color: var(--yellow);
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--yellow);
  transition: var(--transition);
}

.nav-link:hover::after {
  width: 100%;
}

.header-actions {
  display: flex;
  gap: 15px;
  align-items: center;
}

.btn-login {
  background: transparent;
  border: 2px solid var(--yellow);
  color: var(--yellow);
  padding: 10px 24px;
  border-radius: var(--r-sm);
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
  text-decoration: none;
}

.btn-login:hover {
  background: rgba(255, 221, 45, 0.1);
}

.btn-open-account {
  background: var(--yellow);
  color: var(--black);
  padding: 10px 24px;
  border-radius: var(--r-sm);
  font-weight: 600;
  border: none;
  cursor: pointer;
  transition: var(--transition);
  text-decoration: none;
  display: inline-block;
}

.btn-open-account:hover {
  background: var(--yellow-hover);
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(255, 221, 45, 0.3);
}

/* ── Дропдаун пользователя ── */
.user-menu {
  position: relative;
  cursor: pointer;
}

.user-profile {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 16px;
  background: var(--card-bg);
  border-radius: var(--r-lg);
  border: 1px solid var(--border);
  transition: var(--transition);
}

.user-profile:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: var(--yellow);
}

.user-avatar {
  width: 36px;
  height: 36px;
  background: var(--yellow);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--black);
  font-weight: bold;
  font-size: 14px;
  position: relative;
}

.user-name {
  font-weight: 600;
  font-size: 14px;
  color: var(--text);
}

.admin-badge {
  background: var(--yellow);
  color: var(--black);
  font-size: 10px;
  padding: 2px 6px;
  border-radius: 4px;
  margin-left: 6px;
  font-weight: 700;
}

.user-dropdown {
  position: absolute;
  top: calc(100% + 10px);
  right: 0;
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: var(--r-md);
  min-width: 260px;
  box-shadow: var(--shadow);
  z-index: 1001;
}

.user-dropdown-header {
  padding: 15px 20px;
  border-bottom: 1px solid var(--border);
}

.user-dropdown-info div {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  margin-bottom: 8px;
  color: var(--text-sec);
}

.user-dropdown-info div span:last-child {
  color: var(--text);
  font-weight: 500;
}

.balance-value {
  color: var(--yellow) !important;
  font-weight: 600 !important;
}

.current-subscription {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  background: rgba(255, 221, 45, 0.1);
  color: var(--yellow) !important;
  padding: 3px 10px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600 !important;
}

.user-dropdown-menu {
  list-style: none;
  padding: 10px 0;
}

.user-dropdown-menu li a {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 20px;
  color: var(--text);
  text-decoration: none;
  transition: var(--transition);
  font-size: 14px;
}

.user-dropdown-menu li a:hover {
  background: rgba(255, 255, 255, 0.05);
  color: var(--yellow);
}

.user-dropdown-menu li a i {
  width: 20px;
  text-align: center;
}

.separator-item {
  border-top: 1px solid var(--border);
  margin-top: 5px;
  padding-top: 5px;
}

.admin-link {
  color: var(--yellow) !important;
}

/* ── Герой ── */
.hero {
  padding: 160px 0 100px;
  background:
    linear-gradient(rgba(28, 28, 30, 0.9), rgba(44, 44, 46, 0.9)),
    url('https://images.unsplash.com/photo-1563013544-824ae1b704d3?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80');
  background-size: cover;
  background-position: center;
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 80% 20%, rgba(255, 221, 45, 0.1) 0%, transparent 50%);
}

.hero-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  position: relative;
  z-index: 1;
}

.hero-content {
  max-width: 600px;
}

.hero-title {
  font-size: 48px;
  font-weight: 800;
  margin-bottom: 20px;
  line-height: 1.2;
}

.hero-title span {
  background: var(--yellow-grad);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.hero-subtitle {
  font-size: 20px;
  color: var(--text-sec);
  margin-bottom: 40px;
  max-width: 500px;
}

.hero-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
}

.btn-hero {
  padding: 15px 40px;
  font-size: 18px;
}

.hero-features {
  display: flex;
  gap: 30px;
  margin-top: 50px;
}

.hero-feature {
  display: flex;
  align-items: center;
  gap: 12px;
}

.feature-icon {
  width: 50px;
  height: 50px;
  background: rgba(255, 221, 45, 0.1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--yellow);
  font-size: 20px;
}

.feature-text {
  font-size: 16px;
  font-weight: 500;
}

/* ── Карты ── */
.cards-section {
  padding: 100px 0;
  background: var(--gradient);
}

.section-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.section-header {
  text-align: center;
  margin-bottom: 60px;
}

.section-title {
  font-size: 36px;
  font-weight: 700;
  margin-bottom: 15px;
}

.section-subtitle {
  font-size: 18px;
  color: var(--text-sec);
  max-width: 600px;
  margin: 0 auto;
}

.highlight {
  color: var(--yellow);
  font-weight: 600;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 30px;
  align-items: stretch;
}

.card-item {
  background: var(--card-bg);
  border-radius: var(--r-lg);
  padding: 40px 30px;
  border: 1px solid var(--border);
  transition: var(--transition);
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.card-item::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 5px;
  background: var(--yellow-grad);
}

.card-item:hover {
  transform: translateY(-10px);
  box-shadow: var(--shadow);
  border-color: var(--yellow);
}

.card-icon {
  width: 60px;
  height: 60px;
  background: rgba(255, 221, 45, 0.1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 25px;
  color: var(--yellow);
  font-size: 24px;
}

.card-title {
  font-size: 22px;
  font-weight: 700;
  margin-bottom: 15px;
}

.card-description {
  color: var(--text-sec);
  margin-bottom: 25px;
  line-height: 1.6;
}

.card-features {
  list-style: none;
  margin-bottom: 30px;
  flex-grow: 1;
}

.card-features li {
  padding: 8px 0;
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
}

.card-features li i {
  color: var(--success);
}

.btn-card {
  background: var(--yellow);
  color: var(--black);
  padding: 12px 30px;
  border-radius: var(--r-sm);
  font-weight: 600;
  border: none;
  cursor: pointer;
  transition: var(--transition);
  width: 100%;
  display: block;
  text-align: center;
  text-decoration: none;
  margin-top: auto;
}

.btn-card:hover {
  background: var(--yellow-hover);
  transform: translateY(-2px);
}

/* ── Подписки ── */
.subscriptions-section {
  padding: 100px 0;
  background: rgba(28, 28, 30, 0.95);
}

.subscriptions-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 30px;
  margin-top: 50px;
  align-items: stretch;
}

.subscription-card {
  background: var(--card-bg);
  border-radius: var(--r-lg);
  padding: 40px 30px;
  border: 2px solid rgba(255, 255, 255, 0.1);
  transition: var(--transition);
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.subscription-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow);
}

.subscription-card.featured {
  border-color: var(--yellow);
  background: linear-gradient(135deg, rgba(44, 44, 46, 0.95), rgba(28, 28, 30, 0.95));
}

.subscription-header {
  text-align: center;
  margin-bottom: 30px;
}

.subscription-icon {
  font-size: 48px;
  margin-bottom: 15px;
}

.subscription-name {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 10px;
}

.subscription-price {
  font-size: 28px;
  font-weight: 800;
  color: var(--yellow);
}

.subscription-features {
  list-style: none;
  margin-bottom: 35px;
  flex-grow: 1;
}

.subscription-features li {
  padding: 10px 0;
  display: flex;
  align-items: center;
  gap: 12px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  font-size: 14px;
}

.subscription-features li:last-child {
  border-bottom: none;
}

.subscription-features li i {
  color: var(--yellow);
  font-size: 14px;
}

.btn-subscribe {
  background: var(--yellow);
  border: none;
  color: var(--black);
  padding: 12px 30px;
  border-radius: var(--r-sm);
  font-weight: 600;
  width: 100%;
  cursor: pointer;
  transition: var(--transition);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin-top: auto;
  text-decoration: none;
  font-size: 15px;
}

.btn-subscribe:hover:not(.btn-disabled) {
  background: var(--yellow-hover);
  transform: translateY(-2px);
}

.btn-disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.current-badge {
  position: absolute;
  top: 20px;
  right: 20px;
  background: var(--yellow);
  color: var(--black);
  padding: 6px 15px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.sub-manage {
  text-align: center;
  margin-top: 40px;
}

.btn-dashboard {
  background: transparent;
  border: 2px solid var(--yellow);
  color: var(--yellow);
  padding: 15px 40px;
  border-radius: var(--r-sm);
  font-size: 18px;
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 10px;
}

.btn-dashboard:hover {
  background: rgba(255, 221, 45, 0.1);
  transform: translateY(-2px);
}

/* ── Услуги ── */
.services-section {
  padding: 100px 0;
  background: rgba(28, 28, 30, 0.95);
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 30px;
  margin-top: 40px;
}

.service-item {
  background: var(--card-bg);
  border-radius: var(--r-lg);
  padding: 40px 30px;
  border: 1px solid var(--border);
  text-align: center;
  transition: var(--transition);
}

.service-item:hover {
  transform: translateY(-5px);
  border-color: var(--yellow);
}

.service-icon {
  width: 80px;
  height: 80px;
  background: rgba(255, 221, 45, 0.1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 25px;
  color: var(--yellow);
  font-size: 32px;
}

.service-title {
  font-size: 20px;
  font-weight: 700;
  margin-bottom: 15px;
}

.service-description {
  color: var(--text-sec);
  line-height: 1.6;
  font-size: 14px;
}

/* ── Футер ── */
.footer {
  background: #0f0f10;
  padding: 80px 0 30px;
  border-top: 1px solid var(--border);
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.footer-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 40px;
  margin-bottom: 50px;
}

.footer-column h3 {
  font-size: 18px;
  font-weight: 700;
  margin-bottom: 25px;
  color: var(--yellow);
}

.footer-desc {
  color: var(--text-sec);
  margin-bottom: 20px;
  font-size: 14px;
}

.footer-links {
  list-style: none;
}

.footer-links li {
  margin-bottom: 12px;
}

.footer-links a {
  color: var(--text-sec);
  text-decoration: none;
  transition: var(--transition);
  font-size: 14px;
}

.footer-links a:hover {
  color: var(--yellow);
  padding-left: 5px;
}

.cities-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.city-item {
  padding: 8px 14px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: var(--r-sm);
  font-size: 13px;
  transition: var(--transition);
  cursor: default;
}

.city-item:hover {
  background: rgba(255, 221, 45, 0.1);
  color: var(--yellow);
}

.contact-info {
  margin-top: 20px;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 15px;
  color: var(--text-sec);
  font-size: 14px;
}

.contact-item i {
  color: var(--yellow);
  width: 20px;
}

.footer-bottom {
  padding-top: 30px;
  border-top: 1px solid var(--border);
  text-align: center;
  color: var(--text-sec);
  font-size: 14px;
}

.footer-addr {
  margin-top: 8px;
  font-size: 12px;
}

.footer-user {
  margin-top: 10px;
  font-size: 12px;
  color: var(--yellow);
}

.footer-user span {
  color: var(--yellow);
}

/* ── Кнопка наверх ── */
.scroll-to-top {
  position: fixed;
  bottom: 30px;
  right: 30px;
  width: 50px;
  height: 50px;
  background: var(--yellow);
  color: var(--black);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  cursor: pointer;
  transition: var(--transition);
  z-index: 100;
  border: none;
}

.scroll-to-top:hover {
  background: var(--yellow-hover);
  transform: translateY(-3px);
}

/* ── Анимации входа ── */
.fade-in {
  opacity: 0;
  transform: translateY(30px);
  transition:
    opacity 0.6s ease,
    transform 0.6s ease;
}

.fade-in.visible {
  opacity: 1;
  transform: translateY(0);
}

.delay-1 {
  transition-delay: 0.15s;
}
.delay-2 {
  transition-delay: 0.3s;
}
.delay-3 {
  transition-delay: 0.45s;
}

/* ── Vue Transitions ── */
.dropdown-enter-active,
.dropdown-leave-active {
  transition:
    opacity 0.2s ease,
    transform 0.2s ease;
}

.dropdown-enter-from,
.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* ── Адаптив ── */
@media (max-width: 1024px) {
  .hero-title {
    font-size: 40px;
  }
}

@media (max-width: 768px) {
  .header-container {
    flex-direction: column;
    gap: 15px;
  }

  .nav-menu {
    gap: 15px;
    flex-wrap: wrap;
    justify-content: center;
  }

  .hero {
    padding: 180px 0 80px;
    text-align: center;
  }

  .hero-features {
    flex-direction: column;
    gap: 20px;
  }

  .hero-content {
    max-width: 100%;
  }

  .section-title {
    font-size: 28px;
  }

  .footer-grid {
    grid-template-columns: 1fr;
    gap: 30px;
  }
}

@media (max-width: 480px) {
  .hero-title {
    font-size: 30px;
  }

  .hero-subtitle {
    font-size: 16px;
  }

  .cards-grid,
  .subscriptions-grid {
    grid-template-columns: 1fr;
  }

  .card-item {
    padding: 30px 20px;
  }
}
</style>
