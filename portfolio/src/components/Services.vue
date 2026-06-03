<template>
  <section id="services" class="section fade-in">
    <div class="section-header">
      <span class="section-tag">SERVICES</span>
      <h2>What I Do</h2>
    </div>

    <div class="services-grid">
      <div class="service-card">
        <div class="service-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <rect x="3" y="3" width="18" height="18" rx="2" ry="2"/>
            <line x1="3" y1="9" x2="21" y2="9"/>
            <line x1="9" y1="21" x2="9" y2="9"/>
          </svg>
        </div>
        <h3>Web Design</h3>
        <p>Modern, responsive websites crafted with attention to detail and a focus on user experience.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="16 18 22 12 16 6"/>
            <polyline points="8 6 2 12 8 18"/>
          </svg>
        </div>
        <h3>Web Applications</h3>
        <p>Interactive, performant applications built with Vue.js and modern tooling.</p>
      </div>

      <div class="service-card">
        <div class="service-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <path d="M12 2L2 7l10 5 10-5-10-5z"/>
            <path d="M2 17l10 5 10-5"/>
            <path d="M2 12l10 5 10-5"/>
          </svg>
        </div>
        <h3>UI Development</h3>
        <p>Beautiful, accessible user interfaces that bring designs to life with clean code.</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 24px;
}

.service-card {
  background: var(--card-bg);
  backdrop-filter: blur(8px);
  padding: 36px 28px;
  border-radius: 24px;
  box-shadow: 0 4px 24px var(--card-shadow);
  border: 1px solid var(--card-border);
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.service-card::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--accent-light), #8b5cf6);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.4s cubic-bezier(0.22, 1, 0.36, 1);
}

.service-card:hover::before {
  transform: scaleX(1);
}

.service-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 16px 40px var(--card-shadow);
  border-color: rgba(236, 72, 153, 0.3);
}

.service-icon {
  width: 56px;
  height: 56px;
  border-radius: 16px;
  background: rgba(236, 72, 153, 0.08);
  color: var(--accent);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
  transition: all 0.3s ease;
}

.service-card:hover .service-icon {
  background: var(--accent);
  color: white;
  transform: scale(1.05) rotate(-3deg);
}

.service-card h3 {
  color: var(--accent-dark);
  margin-bottom: 14px;
  font-size: 1.2rem;
}

.service-card p {
  color: var(--text-muted);
  line-height: 1.85;
}
</style>
