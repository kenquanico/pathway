<script setup lang="ts">
import { onMounted, ref } from 'vue'

const scrolled = ref(false)
const navLinks = ['About', 'Features', 'Customers', 'Updates', 'Help']
const logos = ['Acme Corp', 'Quantum', 'Echo Valley', 'Celestial', 'PULSE', 'APEX']

const featureLinks = [
  {
    icon: 'bolt',
    title: 'Integration ecosystem',
    text: 'Track your progress and motivate your efforts everyday.',
  },
  {
    icon: 'target',
    title: 'Goal setting and tracking',
    text: 'Set and track goals with manageable task breakdowns.',
  },
  {
    icon: 'lock',
    title: 'Secure data encryption',
    text: 'Ensure your data is safe with top-tier encryption.',
  },
  {
    icon: 'bell',
    title: 'Customizable notifications',
    text: 'Get alerts on tasks and deadlines that matter most.',
  },
]

const freeFeatures = ['Up to 5 project members', 'Unlimited tasks and projects', '2GB storage', 'Integrations', 'Basic support']
const proFeatures = ['Up to 50 project members', 'Unlimited tasks and projects', '50GB storage', 'Integrations', 'Priority support', 'Advanced support', 'Export support']
const businessFeatures = [
  'Up to 5 project members',
  'Unlimited tasks and projects',
  '200GB storage',
  'Integrations',
  'Dedicated account manager',
  'Custom fields',
  'Advanced analytics',
  'Export capabilities',
  'API access',
  'Advanced security features',
]

const testimonials = [
  {
    quote: 'As a seasoned designer always on the lookout for innovative tools, Pathway instantly grabbed my attention.',
    name: 'Alex Rivera',
    handle: '@arivercreative',
    avatar: 'AR',
    faded: true,
  },
  {
    quote: 'I was amazed at how quickly we were able to integrate this app into our workflow.',
    name: 'Casey Jordan',
    handle: '@caseyj',
    avatar: 'CJ',
    faded: true,
  },
  {
    quote: 'Adopting this app for our team has streamlined our project management and improved communication across the board.',
    name: 'Jordan Potts',
    handle: '@jpottsdesign',
    avatar: 'JP',
    faded: true,
  },
  {
    quote: 'Our team productivity has skyrocketed since we started using this tool.',
    name: 'Jack Smith',
    handle: '@jsmith',
    avatar: 'JS',
  },
  {
    quote: 'Planning and executing events has never been easier. This app helps me keep track of all the moving parts.',
    name: 'Taylor Kim',
    handle: '@taylorkimm',
    avatar: 'TK',
  },
  {
    quote: 'With this app, we can easily assign tasks, track progress, and manage documents all in one place.',
    name: 'Sam Dawson',
    handle: '@dawsontechops',
    avatar: 'SD',
  },
  {
    quote: 'This app has completely transformed how I manage my projects and deadlines.',
    name: 'Morgan Lee',
    handle: '@morganleewiz',
    avatar: 'ML',
  },
  {
    quote: 'The customizability and integration capabilities of this app are top-notch.',
    name: 'Riley Smith',
    handle: '@rileysmith',
    avatar: 'RS',
  },
  {
    quote: 'Its user-friendly interface and robust features support our diverse needs.',
    name: 'Casey Harper',
    handle: '@casey09',
    avatar: 'CH',
  },
]

const footerGroups = [
  { title: 'Product', links: ['Features', 'Integrations', 'Updates', 'FAQ', 'Pricing'] },
  { title: 'Company', links: ['About', 'Blog', 'Careers', 'Manifesto', 'Press', 'Contact'] },
  { title: 'Resources', links: ['Examples', 'Community', 'Guides', 'Docs'] },
  { title: 'Legal', links: ['Privacy', 'Terms', 'Security'] },
]

const socialIcons = [
  '/assets/social-x.svg',
  '/assets/social-instagram.svg',
  '/assets/social-linkedin.svg',
  '/assets/social-youtube.svg',
  '/assets/social-dribbble.svg',
  '/assets/social-dot.svg',
]

onMounted(() => {
  const handleScroll = () => {
    scrolled.value = window.scrollY > 18
  }

  handleScroll()
  window.addEventListener('scroll', handleScroll, { passive: true })

  const revealEls = document.querySelectorAll<HTMLElement>('[data-reveal]')
  const observer = new IntersectionObserver(
    entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible')
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.12 },
  )

  revealEls.forEach(el => observer.observe(el))
})
</script>

<template>
  <div class="site-shell">
    <div class="template-bar">This page is included in a free SaaS Website Kit. View the complete Kit →</div>

    <header :class="['nav-shell', { 'is-scrolled': scrolled }]">
      <a class="brand" href="#" aria-label="Pathway home">
        <span class="brand-mark">
          <img src="/assets/Default.svg" alt="" />
        </span>
        <span>made by <b>Pathway</b></span>
      </a>

      <nav class="nav-links" aria-label="Primary navigation">
        <a v-for="link in navLinks" :key="link" href="#">{{ link }}</a>
      </nav>

      <a class="nav-cta" href="#">Get for free</a>
    </header>

    <main>
      <section class="hero section-blue" data-reveal>
        <img class="hero-cylinder floaty" src="/assets/cylinder.svg" alt="" />
        <div class="hero-copy">
          <span class="mini-pill">Version 2.0 is here</span>
          <h1>Pathway to<br />productivity</h1>
          <p>
            Celebrate the joy of accomplishment with an app designed to track your progress,
            motivate your efforts, and celebrate your successes.
          </p>
          <div class="button-row">
            <a class="button button-dark" href="#">Get for free</a>
            <a class="button button-ghost" href="#">Learn more <span>→</span></a>
          </div>
        </div>
        <div class="hero-art" aria-hidden="true">
          <img class="visual-main" src="/assets/visual.svg" alt="" />
          <img class="hero-torus floaty-reverse" src="/assets/half-torus.svg" alt="" />
        </div>
      </section>

      <section class="logo-strip" data-reveal>
        <div v-for="logo in logos" :key="logo" class="logo-word">{{ logo }}</div>
      </section>

      <section class="progress-section section-blue" data-reveal>
        <div class="section-heading">
          <span class="eyebrow">Boost your productivity</span>
          <h2>A more effective way<br />to track progress</h2>
          <p>
            Effortlessly turn your ideas into a fully functional, responsive, no-code SaaS
            website in just minutes with the set of free components for Framer.
          </p>
        </div>

        <div class="screenshot-wrap">
          <img class="dashboard-shot" src="/assets/product-image.png" alt="Pathway project management dashboard" />
          <img class="decor decor-torus" src="/assets/half-torus.svg" alt="" />
          <img class="decor decor-pyramid" src="/assets/pyramid.svg" alt="" />
        </div>

        <div class="feature-links">
          <article v-for="feature in featureLinks" :key="feature.title" class="feature-link">
            <span class="feature-icon" :data-icon="feature.icon"></span>
            <h3>{{ feature.title }}</h3>
            <p>{{ feature.text }}</p>
            <a href="#">Learn more →</a>
          </article>
        </div>
      </section>

      <section class="streamline" data-reveal>
        <div class="section-heading compact">
          <span class="eyebrow">Everything you need</span>
          <h2>Streamlined for easy<br />management</h2>
          <p>
            Enjoy customizable lists, team work tools, and smart tracking all in one place.
            Set tasks, get reminders, and see your progress simply and quickly.
          </p>
        </div>

        <div class="feature-cards">
          <article class="big-card">
            <img class="card-art cylinder-card" src="/assets/cylinder.svg" alt="" />
            <h3>Integration ecosystem</h3>
            <p>
              Enhance your productivity by connecting with your favourite tools, keeping all
              your essentials in one place.
            </p>
          </article>
          <article class="big-card">
            <img class="card-art pyramid-card" src="/assets/cube-helix%201.svg" alt="" />
            <h3>Goal setting and tracking</h3>
            <p>
              Define and track your goals, breaking down objectives into achievable tasks to
              keep your targets in sight.
            </p>
          </article>
        </div>
      </section>

      <section class="pricing-preview" data-reveal>
        <div class="section-heading compact">
          <span class="eyebrow">Boost your productivity</span>
          <h2>A more effective way<br />to track progress</h2>
          <p>
            Effortlessly turn your ideas into a fully functional, responsive, no-code SaaS
            website in just minutes with the set of free components for Framer.
          </p>
        </div>

        <div class="pricing-row">
          <article class="price-card small">
            <span class="plan-name">Free</span>
            <strong>$0<small>/monthly</small></strong>
            <a href="#" class="price-button dark">Get started for free</a>
            <ul>
              <li v-for="item in freeFeatures" :key="item">{{ item }}</li>
            </ul>
          </article>

          <article class="phone-card">
            <span class="plan-name">Pro <b>Most Popular</b></span>
            <strong>$9<small>/monthly</small></strong>
            <a href="#" class="price-button light">Sign up now</a>
            <ul>
              <li v-for="item in proFeatures" :key="item">{{ item }}</li>
            </ul>
          </article>

          <article class="price-card business">
            <span class="plan-name">Business</span>
            <strong>$19<small>/monthly</small></strong>
            <a href="#" class="price-button dark">Sign up now</a>
            <ul>
              <li v-for="item in businessFeatures" :key="item">{{ item }}</li>
            </ul>
          </article>
        </div>
      </section>

      <section class="testimonials" data-reveal>
        <div class="section-heading compact">
          <span class="eyebrow">Testimonials</span>
          <h2>What our users say</h2>
        </div>

        <div class="testimonial-grid">
          <article v-for="item in testimonials" :key="item.name + item.handle" :class="['testimonial-card', { faded: item.faded }]">
            <p>{{ item.quote }}</p>
            <div class="person">
              <span>{{ item.avatar }}</span>
              <div>
                <strong>{{ item.name }}</strong>
                <small>{{ item.handle }}</small>
              </div>
            </div>
          </article>
        </div>
      </section>

      <section class="final-cta section-blue" data-reveal>
        <img class="cta-star" src="/assets/emojistar.svg" alt="" />
        <div class="section-heading compact">
          <h2>Sign up for free today</h2>
          <p>
            Celebrate the joy of accomplishment with an app designed to track your progress
            and motivate your efforts.
          </p>
          <div class="button-row centered">
            <a class="button button-dark" href="#">Get for free</a>
            <a class="button button-ghost" href="#">Learn more <span>→</span></a>
          </div>
        </div>
        <img class="cta-helix" src="/assets/helix.svg" alt="" />
      </section>
    </main>

    <footer class="footer">
      <div class="footer-brand">
        <span class="brand-mark">
          <img src="/assets/Default.svg" alt="" />
        </span>
        <p>Effortlessly turn your ideas into a fully functional, responsive, no-code SaaS website.</p>
        <div class="socials">
          <a v-for="icon in socialIcons" :key="icon" href="#" aria-label="Social link">
            <img :src="icon" alt="" />
          </a>
        </div>
      </div>

      <div class="footer-links">
        <div v-for="group in footerGroups" :key="group.title">
          <h3>{{ group.title }}</h3>
          <a v-for="link in group.links" :key="link" href="#">{{ link }}</a>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
:global(*) {
  box-sizing: border-box;
}

:global(html) {
  scroll-behavior: smooth;
}

:global(body) {
  margin: 0;
  min-width: 320px;
  overflow-x: hidden;
  background: #ffffff;
  color: #0b1020;
  font-family: "Ag", "Agrandir", "Plus Jakarta Sans", Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  font-feature-settings: "ss01" on, "liga" on;
}

:global(a) {
  color: inherit;
  text-decoration: none;
}

.site-shell {
  --blue: #263ed1;
  --ink: #0b1020;
  --muted: #546078;
  --pale: #dfe6ff;
  --card: #ffffff;
  --line: rgba(9, 16, 38, 0.1);
  --page: 1180px;
  --wide: 1080px;
  --font-ag: "Ag", "Agrandir", "Plus Jakarta Sans", Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  min-height: 100vh;
  background: #ffffff;
}

[data-reveal] {
  opacity: 0;
  transform: translateY(34px);
  transition: opacity 700ms ease, transform 700ms ease;
}

[data-reveal].is-visible {
  opacity: 1;
  transform: translateY(0);
}

.template-bar {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 26px;
  background: #050505;
  color: rgba(255, 255, 255, 0.68);
  font-size: 10px;
  font-weight: 500;
}

.nav-shell {
  position: sticky;
  top: 0;
  z-index: 30;
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  min-height: 62px;
  padding: 0 max(14px, calc((100vw - var(--page)) / 2 + 12px));
  background: #EBF1FF;
  backdrop-filter: blur(18px);
  transition: border-color 180ms ease, background 180ms ease;
}

.nav-shell.is-scrolled {
  border-bottom: 1px solid rgba(38, 62, 209, 0.12);
  background: rgba(241, 245, 255, 0.92);
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  justify-self: start;
  color: #1a2140;
  font-size: 12px;
  font-weight: 500;
}

.brand-mark {
  display: inline-grid;
  width: 32px;
  height: 32px;
  place-items: center;
  overflow: visible;
  border-radius: 10px;
}

.brand-mark img {
  width: 36px;
  height: 32px;
  object-fit: contain;
}

.nav-links {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 30px;
  color: #37415c;
  font-size: 13px;
  font-weight: 500;
}

.nav-links a {
  transition: color 180ms ease;
}

.nav-links a:hover {
  color: #050915;
}

.nav-cta {
  justify-self: end;
  display: inline-flex;
  min-height: 34px;
  align-items: center;
  border-radius: 999px;
  background: #050505;
  color: #ffffff;
  padding: 0 16px;
  font-size: 12px;
  font-weight: 700;
}

.section-blue {
  background: linear-gradient(180deg, #eef2ff 0%, #dbe4ff 45%, #2541d3 100%);
}

.hero {
  position: relative;
  display: grid;
  min-height: 682px;
  grid-template-columns: minmax(420px, 0.92fr) minmax(520px, 1.08fr);
  align-items: center;
  gap: 24px;
  overflow: hidden;
  padding: 42px max(28px, calc((100vw - var(--page)) / 2 + 28px)) 0;
}

.hero-copy {
  position: relative;
  z-index: 2;
  max-width: 520px;
  padding: 24px 0 86px;
}

.mini-pill,
.eyebrow {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 24px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.54);
  color: #23335e;
  padding: 0 12px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: -0.01em;
}

.hero h1 {
  max-width: 560px;
  margin: 21px 0 17px;
  color: #08102c;
  font-size: clamp(66px, 5.2vw, 92px);
  font-family: var(--font-ag);
  font-weight: 800;
  letter-spacing: -0.055em;
  line-height: 0.94;
}

.hero p,
.section-heading p {
  color: #36456b;
  font-size: 16px;
  font-weight: 600;
  line-height: 1.45;
}

.hero p {
  max-width: 470px;
  margin: 0 0 25px;
}

.button-row {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
}

.button {
  display: inline-flex;
  min-height: 36px;
  align-items: center;
  justify-content: center;
  border-radius: 999px;
  font-size: 13px;
  font-weight: 700;
}

.button-dark {
  background: #050505;
  color: #ffffff;
  padding: 0 18px;
}

.button-ghost {
  color: #10214d;
}

.hero-art {
  position: relative;
  align-self: end;
  height: 620px;
}

.visual-main {
  position: absolute;
  right: -126px;
  bottom: 54px;
  width: clamp(420px, 45vw, 560px);
  max-width: none;
  animation: float 4.8s ease-in-out infinite;
}

.hero-cylinder {
  position: absolute;
  top: 60px;
  left: calc(50% - 186px);
  z-index: 3;
  width: 172px;
}

.hero-torus {
  position: absolute;
  left: -94px;
  bottom: 28px;
  z-index: 4;
  width: 158px;
  transform: rotate(8deg);
}

.floaty {
  animation: float 4s ease-in-out infinite;
}

.floaty-reverse {
  animation: floatReverse 4.2s ease-in-out infinite;
}

.logo-strip {
  display: flex;
  min-height: 84px;
  align-items: center;
  justify-content: center;
  gap: 31px;
  overflow: hidden;
  padding: 0 max(28px, calc((100vw - var(--page)) / 2 + 28px));
  background: #ffffff;
  color: #aeb4c4;
}

.logo-word {
  white-space: nowrap;
  font-size: 15px;
  font-weight: 800;
  letter-spacing: -0.04em;
  opacity: 0.74;
  filter: grayscale(1);
}

.progress-section {
  position: relative;
  overflow: hidden;
  padding: 112px max(28px, calc((100vw - var(--page)) / 2 + 28px)) 82px;
  background: linear-gradient(180deg, #ffffff 0%, #ffffff 61%, #dce5ff 100%);
}

.section-heading {
  position: relative;
  z-index: 3;
  max-width: 620px;
  margin: 0 auto 58px;
  text-align: center;
}

.section-heading.compact {
  margin-bottom: 48px;
}

.section-heading h2 {
  margin: 15px 0 16px;
  color: #09142f;
  font-size: clamp(42px, 3.8vw, 58px);
  font-family: var(--font-ag);
  font-weight: 800;
  letter-spacing: -0.048em;
  line-height: 0.98;
}

.section-heading p {
  max-width: 540px;
  margin: 0 auto;
  font-size: 15px;
}

.screenshot-wrap {
  position: relative;
  z-index: 2;
  width: min(var(--wide), 100%);
  margin: 0 auto;
}

.dashboard-shot {
  display: block;
  width: 100%;
  border-radius: 10px;
  filter: drop-shadow(0 16px 28px rgba(10, 18, 46, 0.2));
}

.decor {
  position: absolute;
  z-index: 4;
  pointer-events: none;
}

.decor-torus {
  left: -202px;
  bottom: 10px;
  width: 190px;
  transform: rotate(-10deg);
}

.decor-pyramid {
  right: -202px;
  top: 118px;
  width: 190px;
}

.feature-links {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 36px;
  max-width: var(--wide);
  margin: 42px auto 0;
}

.feature-link {
  color: #08122e;
}

.feature-icon {
  display: block;
  width: 22px;
  height: 22px;
  margin-bottom: 12px;
  border-radius: 7px;
  border: 2px solid #0c1535;
  position: relative;
}

.feature-icon::after {
  content: '';
  position: absolute;
  inset: 5px;
  border-radius: 50%;
  background: #0c1535;
}

.feature-link h3 {
  margin: 0 0 8px;
  font-size: 15px;
  font-weight: 800;
  letter-spacing: -0.04em;
}

.feature-link p {
  min-height: 48px;
  margin: 0 0 8px;
  color: #526079;
  font-size: 13px;
  line-height: 1.35;
}

.feature-link a {
  color: #142051;
  font-size: 12px;
  font-weight: 800;
}

.streamline,
.pricing-preview,
.testimonials {
  padding: 116px max(28px, calc((100vw - var(--page)) / 2 + 28px));
  background: #ffffff;
}

.streamline {
  padding-top: 94px;
}

.feature-cards {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
  max-width: 900px;
  margin: 0 auto;
}

.big-card {
  display: flex;
  min-height: 430px;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border: 1px solid var(--line);
  border-radius: 16px;
  background: #ffffff;
  box-shadow: 0 12px 24px rgba(10, 18, 46, 0.08);
  padding: 48px 44px 40px;
  text-align: center;
}

.card-art {
  display: block;
  object-fit: contain;
  object-position: center;
  margin: 0 auto 23px;
}

.cylinder-card {
  width: 260px;
  height: 230px;
}

.pyramid-card {
  width: 230px;
  height: 230px;
}

.big-card h3,
.testimonial-card strong {
  color: #111831;
  letter-spacing: -0.04em;
}

.big-card h3 {
  margin: 0 0 12px;
  font-family: var(--font-ag);
  font-size: 20px;
  font-weight: 800;
  line-height: 1.08;
}

.big-card p {
  max-width: 330px;
  margin: 0 auto;
  color: #526079;
  font-size: 15px;
  font-weight: 700;
  line-height: 1.42;
}

.pricing-preview {
  padding-top: 95px;
}

.pricing-row {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  align-items: end;
  gap: 28px;
  max-width: 1080px;
  margin: 0 auto;
}

.price-card,
.phone-card {
  border-radius: 18px;
  padding: 30px;
}

.price-card {
  border: 1px solid rgba(9, 16, 38, 0.1);
  background: #ffffff;
  box-shadow: 0 16px 28px rgba(10, 18, 46, 0.06);
}

.price-card.small {
  min-height: 370px;
}

.phone-card {
  min-height: 470px;
  background: #050505;
  color: #ffffff;
  box-shadow: 0 24px 46px rgba(0, 0, 0, 0.18);
}

.plan-name {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #7b8497;
  font-size: 12px;
  font-weight: 700;
}

.phone-card .plan-name {
  color: #ffffff;
}

.plan-name b {
  border-radius: 999px;
  background: #112a17;
  color: #51d76b;
  padding: 5px 8px;
  font-size: 10px;
}

.price-card strong,
.phone-card strong {
  display: block;
  margin: 26px 0 16px;
  color: inherit;
  font-size: 54px;
  font-weight: 800;
  letter-spacing: -0.08em;
}

.price-card strong small,
.phone-card strong small {
  margin-left: 4px;
  color: #7b8497;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.price-button {
  display: flex;
  min-height: 40px;
  align-items: center;
  justify-content: center;
  border-radius: 6px;
  font-size: 12px;
  font-weight: 800;
}

.price-button.dark {
  background: #050505;
  color: #ffffff;
}

.price-button.light {
  background: #ffffff;
  color: #050505;
}

.price-card ul,
.phone-card ul {
  display: grid;
  gap: 12px;
  margin: 20px 0 0;
  padding: 0;
  list-style: none;
}

.price-card li,
.phone-card li {
  display: flex;
  gap: 9px;
  color: #4d5872;
  font-size: 12px;
  font-weight: 600;
  line-height: 1.35;
}

.phone-card li {
  color: rgba(255, 255, 255, 0.74);
}

.price-card li::before,
.phone-card li::before {
  content: '✓';
  color: currentColor;
}

.business {
  min-height: 440px;
  transform: translateY(-15px);
}

.testimonials {
  padding-top: 52px;
}

.testimonial-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  max-width: 980px;
  margin: 0 auto;
}

.testimonial-card {
  min-height: 166px;
  border: 1px solid rgba(9, 16, 38, 0.1);
  border-radius: 14px;
  background: #ffffff;
  box-shadow: 0 9px 18px rgba(10, 18, 46, 0.06);
  padding: 22px;
}

.testimonial-card.faded {
  opacity: 0.28;
}

.testimonial-card p {
  margin: 0 0 17px;
  color: #34405b;
  font-size: 13px;
  font-weight: 600;
  line-height: 1.42;
}

.person {
  display: flex;
  align-items: center;
  gap: 10px;
}

.person > span {
  display: grid;
  width: 34px;
  height: 34px;
  place-items: center;
  border-radius: 50%;
  background: linear-gradient(135deg, #b9c6ff, #ffb7e8);
  color: #071126;
  font-size: 11px;
  font-weight: 800;
}

.person div {
  display: grid;
  gap: 2px;
}

.person strong {
  font-size: 12px;
  font-weight: 800;
}

.person small {
  color: #727b90;
  font-size: 11px;
  font-weight: 700;
}

.final-cta {
  position: relative;
  display: grid;
  min-height: 430px;
  place-items: center;
  overflow: hidden;
  padding: 92px max(28px, calc((100vw - var(--page)) / 2 + 28px));
  background: linear-gradient(180deg, #eef2ff 0%, #dfe7ff 100%);
}

.final-cta .section-heading {
  margin-bottom: 0;
}

.final-cta h2 {
  font-size: clamp(42px, 4vw, 62px);
}

.centered {
  justify-content: center;
  margin-top: 26px;
}

.cta-star,
.cta-helix {
  position: absolute;
  pointer-events: none;
  object-fit: contain;
}

.cta-star {
  left: max(-18px, calc((100vw - var(--page)) / 2 - 24px));
  bottom: 44px;
  width: 260px;
}

.cta-helix {
  right: max(-24px, calc((100vw - var(--page)) / 2 - 28px));
  bottom: 38px;
  width: 290px;
}

.footer {
  display: grid;
  grid-template-columns: minmax(230px, 1fr) minmax(360px, 1.2fr);
  gap: 60px;
  padding: 46px max(24px, calc((100vw - var(--page)) / 2 + 24px)) 56px;
  background: #050505;
  color: rgba(255, 255, 255, 0.58);
}

.footer-brand p {
  max-width: 250px;
  margin: 18px 0 34px;
  font-size: 12px;
  font-weight: 600;
  line-height: 1.45;
}

.socials {
  display: flex;
  align-items: center;
  gap: 14px;
}

.socials img {
  width: 16px;
  height: 16px;
  opacity: 0.66;
  filter: invert(1);
}

.footer-links {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 34px;
}

.footer-links h3 {
  margin: 0 0 16px;
  color: #ffffff;
  font-size: 12px;
  font-weight: 800;
}

.footer-links a {
  display: block;
  margin-bottom: 13px;
  font-size: 12px;
  font-weight: 600;
}

@keyframes float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-14px);
  }
}

@keyframes floatReverse {
  0%,
  100% {
    transform: rotate(42deg) translateY(0);
  }
  50% {
    transform: rotate(42deg) translateY(12px);
  }
}

@media (max-width: 680px) {
  .nav-shell {
    grid-template-columns: 1fr auto;
  }

  .nav-links {
    display: none;
  }

  .hero {
    grid-template-columns: 1fr;
    min-height: auto;
    padding-top: 56px;
  }

  .hero-copy {
    max-width: 680px;
    padding-bottom: 10px;
  }

  .hero-art {
    height: 500px;
  }

  .visual-main {
    right: 50%;
    width: min(650px, 112vw);
    transform: translateX(50%);
  }

  .hero-cylinder {
    left: auto;
    right: 28px;
  }

  .feature-links,
  .pricing-row,
  .testimonial-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .business {
    transform: none;
  }

  .phone-card {
    min-height: 430px;
  }
}

@media (max-width: 560px) {
  .template-bar {
    padding: 0 14px;
    text-align: center;
  }

  .nav-shell {
    min-height: 58px;
    padding: 0 18px;
  }

  .brand span:last-child {
    display: none;
  }

  .hero {
    padding-inline: 20px;
  }

  .hero h1 {
    max-width: 390px;
  }

  .hero-art {
    height: 360px;
  }

  .hero-torus {
    right: 8px;
  }

  .logo-strip {
    justify-content: flex-start;
    overflow-x: auto;
  }

  .progress-section,
  .streamline,
  .pricing-preview,
  .testimonials {
    padding-block: 76px;
  }

  .decor {
    display: none;
  }

  .feature-links,
  .feature-cards,
  .pricing-row,
  .testimonial-grid,
  .footer,
  .footer-links {
    grid-template-columns: 1fr;
  }

  .feature-link p {
    min-height: auto;
  }

  .big-card {
    min-height: auto;
    padding: 32px 24px;
  }

  .card-art {
    height: 180px;
  }

  .price-card.small,
  .phone-card,
  .business {
    min-height: auto;
  }

  .testimonial-card.faded {
    display: none;
  }

  .final-cta {
    min-height: 520px;
    padding-top: 160px;
    padding-bottom: 160px;
  }

  .cta-star {
    top: 18px;
    bottom: auto;
    left: -24px;
  }

  .cta-helix {
    right: -36px;
    bottom: 4px;
  }

  .footer {
    gap: 38px;
  }

  .footer-links {
    gap: 18px;
  }
}
</style>
