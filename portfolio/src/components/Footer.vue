<template>
  <footer>
    <p>&copy; 2026 <strong>ASHIMWE Sam Bella Keilla</strong> &mdash; Software Developer</p>
    <p class="footer-tagline">Building digital experiences through code.</p>
    <div class="footer-links">
      <a href="mailto:bella.keilla7@gmail.com" aria-label="Email">Email</a>
      <span class="footer-divider">/</span>
      <a href="https://github.com" target="_blank" rel="noopener" aria-label="GitHub">GitHub</a>
      <span class="footer-divider">/</span>
      <a href="https://linkedin.com" target="_blank" rel="noopener" aria-label="LinkedIn">LinkedIn</a>
    </div>
  </footer>
</template>

<style scoped>
footer {
  text-align: center;
  padding: 40px;
  color: var(--text-light);
  font-size: 0.9rem;
  border-top: 1px solid var(--footer-border);
  transition: border-color 0.4s ease, color 0.4s ease;
}

.footer-tagline {
  margin-top: 6px;
  font-size: 0.85rem;
  opacity: 0.7;
}

.footer-links {
  margin-top: 14px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
}

.footer-links a {
  color: var(--accent);
  text-decoration: none;
  font-size: 0.85rem;
  font-weight: 500;
  transition: color 0.3s ease;
}

.footer-links a:hover {
  color: var(--accent-light);
  text-decoration: underline;
}

.footer-divider {
  opacity: 0.3;
  color: var(--text-muted);
}
</style>
