<template>
  <section id="about" class="section fade-in">
    <div class="section-header">
      <span class="section-tag">ABOUT ME</span>
      <h2>Passionate About Building Digital Solutions</h2>
    </div>

    <div class="about-grid">
      <div class="about-content">
        <p class="intro">
          Hello, I'm
          <strong>ASHIMWE Sam Bella Keilla</strong>,
          a Software Development student from Kigali, Rwanda.
        </p>

        <p>
          I enjoy transforming ideas into modern websites and
          interactive applications that solve real-world problems.
          My focus is on creating fast, responsive, and visually
          appealing digital experiences.
        </p>

        <p>
          Beyond coding, I enjoy learning new technologies,
          improving my design skills, and working on projects
          that create value for businesses and communities.
        </p>

        <div class="about-buttons">
          <a href="#projects" class="primary-btn">View My Projects</a>
          <a href="#contact" class="secondary-btn">Contact Me</a>
        </div>
      </div>

      <div class="cards">
        <div class="card">
          <div class="card-icon">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M22 10v6M2 10l10-5 10 5-10 5z"/>
              <path d="M6 12v5c3 3 9 3 12 0v-5"/>
            </svg>
          </div>
          <h3>Education</h3>
          <p>SOS Technical Secondary School</p>
        </div>

        <div class="card">
          <div class="card-icon">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
              <circle cx="12" cy="10" r="3"/>
            </svg>
          </div>
          <h3>Location</h3>
          <p>Kigali, Rwanda</p>
        </div>

        <div class="card">
          <div class="card-icon">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <rect x="2" y="3" width="20" height="14" rx="2" ry="2"/>
              <line x1="8" y1="21" x2="16" y2="21"/>
              <line x1="12" y1="17" x2="12" y2="21"/>
            </svg>
          </div>
          <h3>Specialization</h3>
          <p>Frontend Development &amp; UI Design</p>
        </div>

        <div class="card">
          <div class="card-icon">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/>
            </svg>
          </div>
          <h3>Goal</h3>
          <p>Building impactful digital products</p>
        </div>
      </div>
    </div>

    <div class="achievement-section">
      <div class="achievement">
        <h3>10+</h3>
        <p>Projects Built</p>
      </div>

      <div class="achievement">
        <h3>5+</h3>
        <p>Technologies Used</p>
      </div>

      <div class="achievement">
        <h3>100%</h3>
        <p>Responsive Design</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.card {
  padding: 24px;
}

.card-icon {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  background: rgba(236, 72, 153, 0.1);
  color: var(--accent);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 16px;
  transition: all 0.3s ease;
}

.card:hover .card-icon {
  background: var(--accent);
  color: white;
  transform: scale(1.05);
}
</style>
