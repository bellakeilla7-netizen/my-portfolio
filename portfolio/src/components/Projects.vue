<template>
  <section id="projects" class="section fade-in">
    <div class="section-header">
      <span class="section-tag">PROJECTS</span>
      <h2>Things I've Built</h2>
    </div>

    <div class="projects-grid">
      <div class="project-card" style="--i:1">
        <div class="project-accent"></div>
        <h3>SmartCommute Rwanda</h3>
        <p>
          Helping commuters compare routes and transport costs across Kigali
          with an intuitive, real-time interface.
        </p>
        <div class="project-meta">
          <span>Vue.js</span>
          <span>Route Planner</span>
          <span>UX Design</span>
        </div>
        <a href="#contact" class="project-btn">Request Demo</a>
      </div>

      <div class="project-card" style="--i:2">
        <div class="project-accent"></div>
        <h3>Tourism Platform</h3>
        <p>
          Showcasing Rwanda's top destinations and cultural experiences
          through an immersive, responsive web experience.
        </p>
        <div class="project-meta">
          <span>UI/UX</span>
          <span>Responsive</span>
          <span>Design</span>
        </div>
        <a href="#contact" class="project-btn">Work Together</a>
      </div>

      <div class="project-card" style="--i:3">
        <div class="project-accent"></div>
        <h3>Student Hub</h3>
        <p>
          A centralized platform for students to access notes, internships,
          and opportunities in one place.
        </p>
        <div class="project-meta">
          <span>Education</span>
          <span>Community</span>
          <span>Web App</span>
        </div>
        <a href="#contact" class="project-btn">Start Project</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.project-card {
  position: relative;
  overflow: hidden;
  animation: cardIn 0.5s ease backwards;
  animation-delay: calc(var(--i) * 0.1s);
}

@keyframes cardIn {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}

.project-accent {
  position: absolute;
  top: 0;
  left: 0;
  width: 4px;
  height: 0;
  background: linear-gradient(180deg, var(--accent-light), #8b5cf6);
  border-radius: 0 0 4px 4px;
  transition: height 0.4s cubic-bezier(0.22, 1, 0.36, 1);
}

.project-card:hover .project-accent {
  height: 100%;
}
</style>
