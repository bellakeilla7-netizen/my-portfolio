<template>
  <section class="hero fade-in visible">
    <div class="hero-content">
      <span class="badge">Available for Internships &amp; Freelance Work</span>

      <h1>
        Hi, I'm
        <span class="name">ASHIMWE Sam Bella Keilla</span>
        <span class="tagline">
          Building
          <span class="gradient-text">digital experiences</span>
          through code.
        </span>
      </h1>

      <p>
        I'm a Software Developer based in Kigali, Rwanda.
        I specialize in creating modern websites, web applications,
        and digital solutions that combine creativity, performance,
        and user experience.
      </p>

      <div class="hero-buttons">
        <a href="#projects" class="primary-btn">View Projects</a>
        <a href="#contact" class="secondary-btn">Contact Me</a>
      </div>

      <div class="social-links">
        <a href="mailto:bella.keilla7@gmail.com" aria-label="Email" title="Email">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
            <polyline points="22,6 12,13 2,6"/>
          </svg>
        </a>
        <a href="https://github.com" target="_blank" rel="noopener" aria-label="GitHub" title="GitHub">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0 0 24 12c0-6.63-5.37-12-12-12z"/>
          </svg>
        </a>
        <a href="https://linkedin.com" target="_blank" rel="noopener" aria-label="LinkedIn" title="LinkedIn">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
            <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
          </svg>
        </a>
      </div>

      <div class="hero-stats">
        <div class="stat">
          <h3>10+</h3>
          <span>Projects</span>
        </div>
        <div class="stat">
          <h3>5+</h3>
          <span>Technologies</span>
        </div>
        <div class="stat">
          <h3>100%</h3>
          <span>Responsive</span>
        </div>
      </div>
    </div>

    <div class="hero-image">
      <div class="image-wrapper">
        <div class="image-glow"></div>
        <img :src="profileImage" alt="ASHIMWE Sam Bella Keilla" class="profile-image" />
      </div>
    </div>
  </section>
</template>

<script setup>
import profileImage from "../assets/me.png";
</script>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 160px 8% 80px;
  gap: 60px;
  max-width: 1300px;
  margin: 0 auto;
}

.hero-content {
  max-width: 620px;
}

.badge {
  display: inline-block;
  background: var(--badge-bg);
  color: var(--accent);
  padding: 10px 22px;
  border-radius: 999px;
  margin-bottom: 28px;
  font-weight: 600;
  font-size: 0.9rem;
  letter-spacing: 0.02em;
  border: 1px solid rgba(236, 72, 153, 0.15);
}

.hero h1 {
  font-size: 3.5rem;
  line-height: 1.15;
  margin-bottom: 24px;
  color: var(--heading);
}

.hero h1 .name {
  display: block;
  font-size: 2.8rem;
  margin-top: 12px;
  margin-bottom: 18px;
  color: var(--accent);
  font-weight: 800;
  line-height: 1.2;
}

.tagline {
  display: block;
  font-size: 1.7rem;
  font-weight: 500;
  color: var(--text-light);
}

.gradient-text {
  background: linear-gradient(90deg, var(--accent-light), #8b5cf6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.hero p {
  font-size: 1.05rem;
  line-height: 1.9;
  margin-bottom: 34px;
  color: var(--text-muted);
}

.hero-buttons {
  display: flex;
  gap: 18px;
  flex-wrap: wrap;
}

.hero-image {
  width: 400px;
  height: 400px;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-shrink: 0;
}

.image-wrapper {
  position: relative;
  width: 100%;
  height: 100%;
  border-radius: 42px;
  overflow: hidden;
  box-shadow: 0 30px 60px rgba(236, 72, 153, 0.18);
}

.image-glow {
  position: absolute;
  inset: -20px;
  background: radial-gradient(circle at 50% 50%, rgba(236, 72, 153, 0.15), transparent 70%);
  z-index: 0;
  animation: glowPulse 4s ease-in-out infinite;
}

@keyframes glowPulse {
  0%, 100% { opacity: 0.5; }
  50% { opacity: 1; }
}

.image-wrapper::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 42px;
  border: 2px solid rgba(236, 72, 153, 0.1);
  pointer-events: none;
  z-index: 2;
}

.profile-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  position: relative;
  z-index: 1;
}

@media (max-width: 1024px) {
  .hero {
    flex-direction: column-reverse;
    text-align: center;
    padding: 140px 6% 60px;
    gap: 40px;
  }

  .hero h1 { font-size: 2.8rem; }
  .hero h1 .name { font-size: 2.2rem; }
  .tagline { font-size: 1.3rem; }
  .hero-buttons { justify-content: center; }
  .hero-stats { justify-content: center; }
  .social-links { justify-content: center; }
  .hero-image { width: 300px; height: 300px; }
}

@media (max-width: 480px) {
  .hero { padding: 120px 6% 40px; }
  .hero h1 { font-size: 2.2rem; }
  .hero h1 .name { font-size: 1.7rem; }
  .tagline { font-size: 1.1rem; }
  .hero-image { width: 220px; height: 220px; }
}
</style>
