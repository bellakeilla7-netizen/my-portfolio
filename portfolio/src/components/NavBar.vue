<template>
  <nav class="navbar" :class="{ scrolled: isScrolled }">
    <div class="nav-inner">
      <a href="#" class="logo" @click.prevent="scrollToTop">
        <span class="logo-dot"></span>
        Bella.dev
      </a>

      <ul class="nav-links" ref="navLinksRef" :class="{ open: mobileOpen }" @mouseleave="hoveredSection = ''">
        <li v-for="link in links" :key="link.id">
          <a
            :href="'#' + link.id"
            :class="{ active: activeSection === link.id }"
            @mouseenter="hoveredSection = link.id"
            @click="mobileOpen = false"
            ref="linkRefs"
          >{{ link.label }}</a>
        </li>
        <li class="indicator-wrap" :style="indicatorStyle">
          <span class="nav-indicator"></span>
        </li>
      </ul>

      <div class="nav-actions">
        <button class="theme-btn" @click="$emit('toggle-theme')" :aria-label="darkMode ? 'Switch to light mode' : 'Switch to dark mode'" :title="darkMode ? 'Light mode' : 'Dark mode'">
          <svg v-if="darkMode" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="5"/>
            <line x1="12" y1="1" x2="12" y2="3"/>
            <line x1="12" y1="21" x2="12" y2="23"/>
            <line x1="4.22" y1="4.22" x2="5.64" y2="5.64"/>
            <line x1="18.36" y1="18.36" x2="19.78" y2="19.78"/>
            <line x1="1" y1="12" x2="3" y2="12"/>
            <line x1="21" y1="12" x2="23" y2="12"/>
            <line x1="4.22" y1="19.78" x2="5.64" y2="18.36"/>
            <line x1="18.36" y1="5.64" x2="19.78" y2="4.22"/>
          </svg>
          <svg v-else width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>
          </svg>
        </button>

        <button class="menu-btn" @click="mobileOpen = !mobileOpen" aria-label="Toggle menu">
          <span :class="['hamburger', { open: mobileOpen }]"></span>
        </button>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from "vue";

const props = defineProps({ darkMode: Boolean });
defineEmits(["toggle-theme"]);

const activeSection = ref("");
const hoveredSection = ref("");
const isScrolled = ref(false);
const mobileOpen = ref(false);
const linkRefs = ref([]);
const navLinksRef = ref(null);

const links = [
  { id: "about", label: "About" },
  { id: "experience", label: "Experience" },
  { id: "services", label: "Services" },
  { id: "skills", label: "Skills" },
  { id: "projects", label: "Projects" },
  { id: "contact", label: "Contact" },
];

const indicatorStyle = computed(() => {
  const target = hoveredSection.value || activeSection.value;
  const idx = links.findIndex((l) => l.id === target);
  if (idx < 0 || mobileOpen.value) return { opacity: 0 };

  const els = linkRefs.value;
  if (!els || !els[idx]) return { opacity: 0 };

  const el = els[idx];
  const parent = navLinksRef.value;
  if (!parent) return { opacity: 0 };

  const parentRect = parent.getBoundingClientRect();
  const elRect = el.getBoundingClientRect();

  return {
    width: `${elRect.width}px`,
    transform: `translateX(${elRect.left - parentRect.left}px)`,
    opacity: 1,
  };
});

const scrollToTop = () => window.scrollTo({ top: 0, behavior: "smooth" });

const handleScroll = () => {
  isScrolled.value = window.scrollY > 60;

  const sections = document.querySelectorAll("section");
  sections.forEach((section) => {
    const top = section.offsetTop - 200;
    const height = section.offsetHeight;
    if (window.scrollY >= top && window.scrollY < top + height) {
      activeSection.value = section.id;
    }
  });
};

onMounted(() => {
  window.addEventListener("scroll", handleScroll, { passive: true });
  handleScroll();
  nextTick(() => handleScroll());
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  padding: 0;
  transition: all 0.35s ease;
  background: var(--nav-bg);
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
  box-shadow: 0 1px 0 rgba(236, 72, 153, 0.08);
}

.navbar.scrolled {
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.06);
}

.nav-inner {
  max-width: 1300px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 8%;
  transition: padding 0.35s ease;
}

.scrolled .nav-inner {
  padding: 14px 8%;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--accent);
  text-decoration: none;
  transition: transform 0.3s ease;
}

.logo:hover {
  transform: scale(1.03);
}

.logo-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent-light), #8b5cf6);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.5); opacity: 0.7; }
}

.nav-links {
  display: flex;
  gap: 0;
  list-style: none;
  position: relative;
}

.nav-links li {
  position: relative;
  z-index: 2;
}

.nav-links a {
  position: relative;
  text-decoration: none;
  color: var(--text-light);
  font-weight: 500;
  font-size: 0.95rem;
  transition: color 0.3s ease;
  padding: 8px 18px;
  display: block;
  white-space: nowrap;
}

.nav-links a:hover {
  color: var(--accent);
}

.nav-links a.active {
  color: var(--accent);
  font-weight: 600;
}

.indicator-wrap {
  position: absolute;
  bottom: 0;
  left: 0;
  height: 100%;
  display: flex;
  align-items: center;
  z-index: 1;
  transition: all 0.4s cubic-bezier(0.22, 1, 0.36, 1);
  pointer-events: none;
}

.nav-indicator {
  width: 100%;
  height: 32px;
  border-radius: 10px;
  background: linear-gradient(135deg, rgba(236, 72, 153, 0.12), rgba(139, 92, 246, 0.12));
  border: 1px solid rgba(236, 72, 153, 0.15);
  display: block;
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.theme-btn {
  width: 38px;
  height: 38px;
  border-radius: 12px;
  border: 1px solid var(--card-border);
  background: var(--card-bg);
  color: var(--accent);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

.theme-btn:hover {
  background: var(--accent);
  color: white;
  border-color: var(--accent);
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(236, 72, 153, 0.15);
}

.menu-btn {
  display: none;
  border: none;
  background: transparent;
  width: 28px;
  height: 28px;
  cursor: pointer;
  position: relative;
}

.hamburger,
.hamburger::before,
.hamburger::after {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--text-light);
  border-radius: 2px;
  transition: all 0.3s ease;
  position: absolute;
  left: 2px;
}

.hamburger { top: 13px; }
.hamburger::before { content: ""; top: -7px; }
.hamburger::after { content: ""; top: 7px; }
.hamburger.open { background: transparent; }
.hamburger.open::before { top: 0; transform: rotate(45deg); }
.hamburger.open::after { top: 0; transform: rotate(-45deg); }

@media (max-width: 768px) {
  .nav-inner { padding: 16px 6%; }
  .scrolled .nav-inner { padding: 12px 6%; }
  .menu-btn { display: block; }

  .nav-links {
    position: absolute;
    top: 60px;
    right: 6%;
    width: 220px;
    flex-direction: column;
    background: var(--nav-bg);
    backdrop-filter: blur(20px);
    padding: 16px;
    border-radius: 16px;
    border: 1px solid var(--card-border);
    box-shadow: 0 16px 40px rgba(0, 0, 0, 0.1);
    gap: 4px;
    opacity: 0;
    pointer-events: none;
    transform: translateY(-12px);
    transition: all 0.3s ease;
  }

  .nav-links.open {
    opacity: 1;
    pointer-events: all;
    transform: translateY(0);
  }

  .nav-links a {
    padding: 10px 14px;
    border-radius: 8px;
  }

  .nav-links a.active {
    background: rgba(236, 72, 153, 0.08);
  }

  .indicator-wrap {
    display: none;
  }
}
</style>
