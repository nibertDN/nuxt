<script setup lang="ts">
const navItems = [
  { label: 'Home', href: '#home' },
  { label: 'About', href: '#about' },
  { label: 'Skills', href: '#skills' },
  { label: 'Projects', href: '#projects' },
  { label: 'Experience', href: '#experience' },
  { label: 'Contact', href: '#contact' },
]

const isMenuOpen = ref(false)
const scrollY = ref(0)

const onScroll = () => {
  scrollY.value = window.scrollY
}

onMounted(() => {
  onScroll()
  window.addEventListener('scroll', onScroll, { passive: true })
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
})

const closeMenu = () => {
  isMenuOpen.value = false
}
</script>

<template>
  <header class="site-header" :class="{ scrolled: scrollY > 24 }">
    <nav class="nav-shell" aria-label="Primary navigation">
      <a class="brand" href="#home" @click="closeMenu">
        <span class="brand-mark">D</span>
        <span>Dandoy</span>
      </a>

      <button
        class="menu-toggle"
        type="button"
        aria-expanded="isMenuOpen"
        aria-label="Toggle navigation"
        @click="isMenuOpen = !isMenuOpen"
      >
        <span />
        <span />
        <span />
      </button>

      <div class="nav-links" :class="{ open: isMenuOpen }">
        <a
          v-for="item in navItems"
          :key="item.href"
          :href="item.href"
          class="nav-link"
          @click="closeMenu"
        >
          {{ item.label }}
        </a>
      </div>
    </nav>
  </header>
</template>

<style scoped>
.site-header {
  position: sticky;
  top: 0;
  z-index: 1000;
  padding: 1rem 1.25rem;
  transition: all 0.25s ease;
}

.site-header.scrolled {
  padding: 0.75rem 1.25rem;
}

.nav-shell {
  max-width: 1180px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.9rem 1rem;
  border: 1px solid rgba(255,255,255,0.16);
  border-radius: 999px;
  backdrop-filter: blur(18px);
  background: rgba(7, 16, 29, 0.72);
  box-shadow: 0 14px 40px rgba(0, 0, 0, 0.16);
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 0.7rem;
  font-weight: 700;
  color: var(--text);
  text-decoration: none;
}

.brand-mark {
  display: grid;
  place-items: center;
  width: 2.1rem;
  height: 2.1rem;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), #6ee7ff);
  color: #04111d;
  font-weight: 800;
}

.menu-toggle {
  display: none;
  flex-direction: column;
  gap: 0.25rem;
  border: 0;
  background: transparent;
  padding: 0.25rem;
}

.menu-toggle span {
  width: 1.35rem;
  height: 2px;
  background: var(--text);
  border-radius: 999px;
}

.nav-links {
  display: flex;
  gap: 1.3rem;
}

.nav-link {
  color: var(--muted);
  text-decoration: none;
  font-size: 0.95rem;
  transition: color 0.2s ease;
}

.nav-link:hover,
.nav-link:focus-visible {
  color: var(--text);
}

@media (max-width: 760px) {
  .site-header {
    padding: 0.8rem 0.8rem 0;
  }

  .nav-shell {
    border-radius: 1.2rem;
    padding: 0.85rem 1rem;
  }

  .menu-toggle {
    display: inline-flex;
  }

  .nav-links {
    position: absolute;
    top: calc(100% + 0.7rem);
    left: 1rem;
    right: 1rem;
    flex-direction: column;
    padding: 0.75rem;
    border-radius: 1rem;
    background: rgba(7, 16, 29, 0.96);
    border: 1px solid rgba(255,255,255,0.14);
    box-shadow: 0 16px 35px rgba(0, 0, 0, 0.2);
    opacity: 0;
    pointer-events: none;
    transform: translateY(-8px);
    transition: all 0.2s ease;
  }

  .nav-links.open {
    opacity: 1;
    pointer-events: auto;
    transform: translateY(0);
  }
}
</style>
