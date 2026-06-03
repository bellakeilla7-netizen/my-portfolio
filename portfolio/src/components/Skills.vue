<template>
  <section id="skills" class="section fade-in">
    <div class="section-header">
      <span class="section-tag">SKILLS</span>
      <h2>Technologies I Work With</h2>
    </div>

    <div class="skills-grid">
      <div class="skill-card" style="--i:1">
        <span class="skill-label">HTML</span>
        <div class="skill-bar"><div class="skill-fill" style="width:90%"></div></div>
      </div>
      <div class="skill-card" style="--i:2">
        <span class="skill-label">CSS</span>
        <div class="skill-bar"><div class="skill-fill" style="width:85%"></div></div>
      </div>
      <div class="skill-card" style="--i:3">
        <span class="skill-label">JavaScript</span>
        <div class="skill-bar"><div class="skill-fill" style="width:75%"></div></div>
      </div>
      <div class="skill-card" style="--i:4">
        <span class="skill-label">Vue.js</span>
        <div class="skill-bar"><div class="skill-fill" style="width:70%"></div></div>
      </div>
      <div class="skill-card" style="--i:5">
        <span class="skill-label">Git</span>
        <div class="skill-bar"><div class="skill-fill" style="width:80%"></div></div>
      </div>
      <div class="skill-card" style="--i:6">
        <span class="skill-label">Tailwind CSS</span>
        <div class="skill-bar"><div class="skill-fill" style="width:72%"></div></div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 16px;
}

.skill-card {
  background: var(--card-bg);
  backdrop-filter: blur(8px);
  padding: 24px 18px;
  border-radius: 18px;
  box-shadow: 0 4px 24px var(--card-shadow);
  border: 1px solid var(--card-border);
  text-align: center;
  color: var(--accent-dark);
  font-weight: 700;
  transition: all 0.3s ease;
  cursor: default;
  animation: cardIn 0.5s ease backwards;
  animation-delay: calc(var(--i) * 0.08s);
}

@keyframes cardIn {
  from { opacity: 0; transform: translateY(20px) scale(0.95); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

.skill-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 32px var(--card-shadow);
  border-color: rgba(236, 72, 153, 0.3);
  background: var(--card-bg);
}

.skill-label {
  display: block;
  margin-bottom: 12px;
  font-size: 0.95rem;
}

.skill-bar {
  height: 4px;
  border-radius: 4px;
  background: rgba(236, 72, 153, 0.1);
  overflow: hidden;
}

.skill-fill {
  height: 100%;
  border-radius: 4px;
  background: linear-gradient(90deg, var(--accent-light), #8b5cf6);
  transition: width 0.8s cubic-bezier(0.22, 1, 0.36, 1);
}
</style>
