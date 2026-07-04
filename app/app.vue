<script setup lang="ts">
useHead({
  title: 'Nibert Adrian Dandoy | Software Engineer Portfolio',
  meta: [
    { name: 'description', content: 'Professional portfolio for Nibert Adrian Dandoy featuring software engineering, product design, and modern frontend development.' },
    { name: 'viewport', content: 'width=device-width, initial-scale=1' },
    { property: 'og:title', content: 'Nibert Adrian Dandoy | Software Engineer Portfolio' },
    { property: 'og:description', content: 'Professional portfolio for Nibert Adrian Dandoy featuring software engineering, product design, and modern frontend development.' },
  ],
})

const heroWords = ['Software Engineer', 'Frontend Developer', 'UI/UX Engineer']
const currentWord = ref(0)
const displayedText = ref('')
const isDeleting = ref(false)

const typeLoop = () => {
  const fullText = heroWords[currentWord.value]
  displayedText.value = isDeleting.value
    ? fullText.substring(0, displayedText.value.length - 1)
    : fullText.substring(0, displayedText.value.length + 1)

  if (!isDeleting.value && displayedText.value === fullText) {
    isDeleting.value = true
    setTimeout(typeLoop, 1400)
    return
  }

  if (isDeleting.value && displayedText.value === '') {
    isDeleting.value = false
    currentWord.value = (currentWord.value + 1) % heroWords.length
  }

  setTimeout(typeLoop, isDeleting.value ? 60 : 90)
}

onMounted(() => {
  setTimeout(typeLoop, 400)

  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible')
        }
      })
    },
    { threshold: 0.16 }
  )

  document.querySelectorAll('.reveal').forEach((el) => observer.observe(el))
})

const skills = [
  { name: 'Nuxt & Vue', level: 95 },
  { name: 'TypeScript', level: 92 },
  { name: 'UI Systems', level: 90 },
  { name: 'Performance', level: 88 },
]

const projects = [
  {
    title: 'Product Experience Platform',
    summary: 'Designed and delivered a premium multi-view dashboard that simplified complex workflows into an elegant, user-friendly product experience.',
    stack: ['Nuxt', 'TypeScript', 'Design Systems'],
  },
  {
    title: 'Digital Launch Site',
    summary: 'Built a polished digital presence with refined storytelling, motion, and conversion-focused interactions for a modern brand.',
    stack: ['Vue', 'Motion', 'SEO'],
  },
  {
    title: 'Performance-Driven Web App',
    summary: 'Created a responsive application balancing clean interface design with scalable architecture and strong technical quality.',
    stack: ['Vue', 'Accessibility', 'Testing'],
  },
]

const experiences = [
  { role: 'Software Engineer', company: 'Independent & Freelance', period: '2021 — Present', description: 'Building modern web solutions, polished interfaces, and scalable product experiences for clients and personal projects.' },
  { role: 'Frontend Developer', company: 'Creative Digital Studio', period: '2018 — 2021', description: 'Worked closely with teams to design and launch responsive web experiences with a strong emphasis on usability and performance.' },
]

const education = [
  { degree: 'Bachelor of Science in Information Technology', school: 'University', period: '2014 — 2018' },
]
</script>

<template>
  <div class="page-shell">
    <ScrollProgress />
    <PortfolioHeader />

    <main id="home">
      <section class="hero section">
        <div class="hero-copy reveal">
          <p class="eyebrow">Available for internships • freelance • full-time</p>
          <h1>
            Hello, I’m <span>Nibert Adrian Dandoy</span><br />
            a <span>{{ displayedText }}<span class="cursor">|</span></span>
          </h1>
          <p class="hero-text">
            I design and build thoughtful digital experiences that combine technical precision, elegant interfaces, and product-minded problem solving.
          </p>
          <div class="hero-actions">
            <a class="btn btn-primary" href="#projects">View Projects</a>
            <a class="btn btn-secondary" href="#contact">Let’s Connect</a>
          </div>
          <ul class="hero-highlights" aria-label="Highlights">
            <li>⚡ Fast, accessible products</li>
            <li>🎨 Premium UI systems</li>
            <li>🧠 Creative engineering</li>
          </ul>
        </div>

        <div class="hero-visual reveal">
          <div class="hero-card">
            <div class="orb orb-one" />
            <div class="orb orb-two" />
            <div class="card-inner">
              <div class="profile-frame">
                <img src="/profile.jpg" alt="Portrait of Nibert Adrian Dandoy" />
              </div>

              <div class="app-dashboard">
                <div class="app-window">
                  <div class="window-bar">
                    <span class="window-dot dot-red" />
                    <span class="window-dot dot-yellow" />
                    <span class="window-dot dot-green" />
                  </div>
                  <div class="window-body">
                    <div class="chip-row">
                      <span class="app-chip">UI/UX</span>
                      <span class="app-chip">Apps</span>
                      <span class="app-chip">Launch</span>
                    </div>
                    <div class="mini-bars">
                      <span />
                      <span />
                      <span />
                    </div>
                  </div>
                </div>

                <div class="stat-card">
                  <p class="stat-label">Live Focus</p>
                  <h3>3+ shipped experiences</h3>
                  <p>Design-led builds with fast interactions and premium presentation.</p>
                </div>
              </div>

              <p class="card-label">Currently focused on</p>
              <h2>Creating refined, high-quality web experiences with modern frontend architecture.</h2>
              <p>From concept to delivery, I focus on clarity, performance, and design that leaves a strong impression.</p>
            </div>
          </div>
          <div class="floating-chip">Interactive • RGB • Modern</div>
        </div>
      </section>

      <section id="about" class="section">
        <SectionHeading
          eyebrow="About me"
          title="Engineering with clarity, craft, and purpose"
          description="I’m a software engineer who values clean code, thoughtful interfaces, and reliable delivery. My work bridges frontend development, user experience, and business impact."
        />
        <div class="about-grid reveal">
          <div class="about-card">
            <h3>What I do</h3>
            <p>Build performant web applications and turn product ideas into polished digital experiences.</p>
          </div>
          <div class="about-card">
            <h3>How I work</h3>
            <p>I combine strategic thinking, modular UI implementation, and attention to accessibility and detail.</p>
          </div>
          <div class="about-card">
            <h3>Why it matters</h3>
            <p>Great products feel effortless. I focus on the systems and interactions that make them memorable.</p>
          </div>
        </div>
      </section>

      <section id="skills" class="section">
        <SectionHeading
          eyebrow="Skills"
          title="A modern toolkit for modern product teams"
          description="I work across frontend, UI systems, and performance optimization to deliver polished experiences end to end."
        />
        <div class="skills-grid reveal">
          <div v-for="skill in skills" :key="skill.name" class="skill-card">
            <div class="skill-row">
              <span>{{ skill.name }}</span>
              <span>{{ skill.level }}%</span>
            </div>
            <div class="bar-track"><div class="bar-fill" :style="{ width: `${skill.level}%` }" /></div>
          </div>
        </div>
      </section>

      <section id="projects" class="section">
        <SectionHeading
          eyebrow="Featured Projects"
          title="Selected work that balances elegance and impact"
          description="Each project emphasizes visual clarity, thoughtful interaction, and measurable product value."
        />
        <div class="projects-grid reveal">
          <article v-for="project in projects" :key="project.title" class="project-card">
            <div class="project-top">
              <h3>{{ project.title }}</h3>
              <span>Case Study</span>
            </div>
            <p>{{ project.summary }}</p>
            <ul class="tag-list">
              <li v-for="tag in project.stack" :key="tag">{{ tag }}</li>
            </ul>
          </article>
        </div>
      </section>

      <section id="experience" class="section">
        <SectionHeading
          eyebrow="Experience"
          title="Building high-quality products in fast-paced teams"
          description="My background spans product-minded startups, freelance delivery, and collaborative engineering teams."
        />
        <div class="timeline reveal">
          <article v-for="item in experiences" :key="item.role" class="timeline-card">
            <p class="timeline-period">{{ item.period }}</p>
            <h3>{{ item.role }}</h3>
            <p class="timeline-company">{{ item.company }}</p>
            <p>{{ item.description }}</p>
          </article>
        </div>
      </section>

      <section id="education" class="section">
        <SectionHeading
          eyebrow="Education"
          title="A strong foundation in systems and problem solving"
          description="Formal training in information technology continues to shape how I approach architecture, product thinking, and implementation."
        />
        <div class="education-card reveal">
          <div v-for="item in education" :key="item.degree" class="edu-item">
            <h3>{{ item.degree }}</h3>
            <p>{{ item.school }}</p>
            <span>{{ item.period }}</span>
          </div>
        </div>
      </section>

      <section id="contact" class="section contact-section reveal">
        <div class="contact-card">
          <p class="eyebrow">Contact</p>
          <h2>Let’s build something remarkable together.</h2>
          <p>Whether you need an internship, freelance support, or a full-time teammate, I’d love to connect.</p>
          <a class="btn btn-primary" href="tel:09772852261">Call 09772852261</a>
        </div>
      </section>
    </main>

    <footer class="footer">
      <p>© 2026 Nibert Adrian Dandoy. Crafted with care and performance in mind.</p>
    </footer>

    <BackToTop />
  </div>
</template>

<style scoped>
:global(:root) {
  --bg: #060b14;
  --surface: rgba(255,255,255,0.06);
  --surface-strong: rgba(255,255,255,0.1);
  --text: #f5f7fb;
  --muted: #9aa8bd;
  --accent: #67e8f9;
  --border: rgba(255,255,255,0.12);
}

:global(html) {
  scroll-behavior: smooth;
}

:global(body) {
  margin: 0;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background:
    radial-gradient(circle at top left, rgba(103, 232, 249, 0.22), transparent 28%),
    linear-gradient(135deg, #02050b 0%, #07111d 55%, #02050b 100%);
  color: var(--text);
  overflow-x: hidden;
}

:global(body::before),
:global(body::after) {
  content: '';
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: -1;
}

:global(body::before) {
  background-image:
    linear-gradient(120deg, rgba(103,232,249,0.12), transparent 20%, rgba(125,211,252,0.08) 40%, transparent 70%, rgba(99,102,241,0.12) 100%);
  animation: rgbShift 8s ease-in-out infinite alternate;
}

:global(body::after) {
  background: radial-gradient(circle at 20% 20%, rgba(103,232,249,0.15), transparent 22%), radial-gradient(circle at 80% 20%, rgba(139,92,246,0.14), transparent 25%);
  filter: blur(30px);
}

:global(*) {
  box-sizing: border-box;
}

:global(a) {
  color: inherit;
}

.page-shell {
  min-height: 100vh;
}

.section {
  max-width: 1180px;
  margin: 0 auto;
  padding: 5rem 1.25rem;
}

.hero {
  display: grid;
  gap: 2rem;
  align-items: center;
  min-height: 92vh;
  padding-top: 2rem;
}

.hero-copy h1 {
  font-size: clamp(2.3rem, 5.2vw, 4.6rem);
  line-height: 1.1;
  margin: 0.3rem 0 1rem;
}

.hero-copy h1 span {
  color: var(--accent);
}

.cursor {
  animation: blink 0.8s step-end infinite;
}

.hero-text {
  max-width: 680px;
  font-size: 1.04rem;
  line-height: 1.8;
  color: var(--muted);
  margin-bottom: 1.4rem;
}

.eyebrow {
  margin: 0 0 0.6rem;
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  color: var(--accent);
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.9rem;
  margin-bottom: 1.25rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 999px;
  padding: 0.9rem 1.2rem;
  font-weight: 700;
  text-decoration: none;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn:hover,
.btn:focus-visible {
  transform: translateY(-2px);
}

.btn-primary {
  background: linear-gradient(135deg, var(--accent), #7dd3fc);
  color: #04111d;
  box-shadow: 0 12px 20px rgba(103, 232, 249, 0.22);
}

.btn-secondary {
  border: 1px solid var(--border);
  background: rgba(255,255,255,0.04);
  color: var(--text);
}

.hero-highlights {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
  padding: 0;
  margin: 0;
  list-style: none;
  color: var(--muted);
}

.hero-card,
.about-card,
.skill-card,
.project-card,
.timeline-card,
.education-card,
.contact-card {
  border: 1px solid var(--border);
  background: var(--surface);
  border-radius: 1.4rem;
  box-shadow: 0 20px 45px rgba(0, 0, 0, 0.16);
  backdrop-filter: blur(20px);
}

.hero-visual {
  position: relative;
}

.hero-card {
  position: relative;
  overflow: hidden;
  min-height: 360px;
  padding: 1.5rem;
  transform: perspective(1000px) rotateY(-6deg);
  transition: transform 0.3s ease;
}

.hero-card::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(103,232,249,0.14), rgba(139,92,246,0.16), rgba(255,255,255,0.06));
  z-index: 0;
  opacity: 0.9;
  pointer-events: none;
}

.hero-card:hover {
  transform: perspective(1000px) rotateY(0deg) translateY(-4px);
}

.profile-frame {
  width: min(220px, 100%);
  aspect-ratio: 1;
  margin: 0 auto 1rem;
  border-radius: 1.5rem;
  padding: 0.35rem;
  background: linear-gradient(135deg, rgba(103,232,249,0.8), rgba(139,92,246,0.8));
  box-shadow: 0 16px 36px rgba(0,0,0,0.22);
}

.profile-frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 1.2rem;
  display: block;
}

.app-dashboard {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 0.8rem;
  margin: 0.4rem 0 1rem;
}

.app-window,
.stat-card {
  position: relative;
  z-index: 1;
  border: 1px solid rgba(255,255,255,0.12);
  background: rgba(5, 10, 20, 0.6);
  border-radius: 1rem;
  padding: 0.8rem;
  box-shadow: inset 0 1px 0 rgba(255,255,255,0.04);
}

.window-bar {
  display: flex;
  gap: 0.35rem;
  margin-bottom: 0.7rem;
}

.window-dot {
  width: 0.6rem;
  height: 0.6rem;
  border-radius: 50%;
  display: inline-block;
}

.dot-red { background: #fb7185; }
.dot-yellow { background: #fbbf24; }
.dot-green { background: #34d399; }

.chip-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
  margin-bottom: 0.7rem;
}

.app-chip {
  padding: 0.3rem 0.55rem;
  border-radius: 999px;
  background: rgba(103,232,249,0.14);
  color: var(--accent);
  font-size: 0.72rem;
  font-weight: 700;
}

.mini-bars {
  display: flex;
  gap: 0.35rem;
  align-items: flex-end;
  height: 2rem;
}

.mini-bars span {
  width: 0.5rem;
  border-radius: 999px;
  background: linear-gradient(180deg, var(--accent), rgba(125,211,252,0.2));
  animation: pulseBar 1.6s ease-in-out infinite alternate;
}

.mini-bars span:nth-child(1) { height: 0.8rem; }
.mini-bars span:nth-child(2) { height: 1.25rem; animation-delay: 0.2s; }
.mini-bars span:nth-child(3) { height: 1.65rem; animation-delay: 0.4s; }

.stat-card h3 {
  margin: 0.2rem 0 0.35rem;
  font-size: 1rem;
}

.stat-label {
  margin: 0;
  color: var(--accent);
  text-transform: uppercase;
  letter-spacing: 0.16em;
  font-size: 0.7rem;
  font-weight: 700;
}

.floating-chip {
  position: absolute;
  right: 1rem;
  bottom: -0.8rem;
  padding: 0.65rem 0.95rem;
  border-radius: 999px;
  background: rgba(7, 16, 29, 0.84);
  border: 1px solid rgba(103,232,249,0.25);
  color: var(--accent);
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  box-shadow: 0 12px 24px rgba(0,0,0,0.2);
}

.orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(24px);
  opacity: 0.6;
}

.orb-one {
  inset: -2rem auto auto -2rem;
  width: 10rem;
  height: 10rem;
  background: rgba(103, 232, 249, 0.32);
}

.orb-two {
  inset: auto -1rem -1.8rem auto;
  width: 8rem;
  height: 8rem;
  background: rgba(125, 211, 252, 0.2);
}

.card-inner {
  position: relative;
  z-index: 1;
}

.card-label {
  color: var(--accent);
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-size: 0.8rem;
  font-weight: 700;
  margin-bottom: 0.8rem;
}

.card-inner h2 {
  margin: 0 0 0.8rem;
  font-size: clamp(1.3rem, 2.3vw, 1.8rem);
}

.card-inner p {
  color: var(--muted);
  line-height: 1.7;
}

.about-grid,
.projects-grid,
.skills-grid {
  display: grid;
  gap: 1rem;
}

.about-grid {
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.about-card,
.skill-card,
.project-card,
.timeline-card,
.education-card,
.contact-card {
  padding: 1.25rem;
}

.about-card h3,
.project-card h3,
.timeline-card h3,
.edu-item h3 {
  margin: 0 0 0.55rem;
}

.about-card p,
.project-card p,
.timeline-card p,
.edu-item p,
.contact-card p {
  color: var(--muted);
  line-height: 1.7;
}

.skills-grid {
  grid-template-columns: repeat(2, minmax(0, 1fr));
}

.skill-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.55rem;
}

.bar-track {
  width: 100%;
  height: 0.6rem;
  border-radius: 999px;
  background: rgba(255,255,255,0.12);
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  border-radius: inherit;
  background: linear-gradient(90deg, var(--accent), #7dd3fc);
}

.projects-grid {
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.project-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  margin-bottom: 0.8rem;
}

.project-top span {
  font-size: 0.8rem;
  color: var(--accent);
}

.tag-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  list-style: none;
  padding: 0;
  margin: 1rem 0 0;
}

.tag-list li {
  padding: 0.38rem 0.7rem;
  border-radius: 999px;
  background: rgba(255,255,255,0.08);
  color: var(--muted);
  font-size: 0.85rem;
}

.timeline {
  display: grid;
  gap: 1rem;
}

.timeline-period,
.edu-item span {
  color: var(--accent);
  font-weight: 700;
  margin-bottom: 0.55rem;
}

.timeline-company {
  font-weight: 600;
  color: var(--text);
}

.education-card {
  display: grid;
  gap: 1rem;
}

.contact-card {
  text-align: center;
  padding: 2rem 1.25rem;
}

.contact-card h2 {
  margin: 0 0 0.75rem;
  font-size: clamp(1.7rem, 3vw, 2.3rem);
}

.footer {
  padding: 1.5rem 1.25rem 2rem;
  text-align: center;
  color: var(--muted);
}

.reveal {
  opacity: 0;
  transform: translateY(24px);
  transition: all 0.7s ease;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

@keyframes blink {
  50% { opacity: 0; }
}

@keyframes rgbShift {
  0% { transform: translate3d(-3%, -2%, 0) scale(1.02); }
  100% { transform: translate3d(3%, 2%, 0) scale(1.04); }
}

@keyframes pulseBar {
  0% { transform: scaleY(0.9); opacity: 0.8; }
  100% { transform: scaleY(1.1); opacity: 1; }
}

@media (max-width: 900px) {
  .about-grid,
  .projects-grid,
  .skills-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 760px) {
  .section {
    padding: 4rem 1rem;
  }

  .hero {
    min-height: auto;
    padding-top: 1rem;
  }

  .hero-copy h1 {
    font-size: 2.2rem;
  }

  .hero-highlights {
    flex-direction: column;
  }
}
</style>
