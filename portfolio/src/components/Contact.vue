<template>
  <section id="contact" class="section fade-in">
    <div class="section-header">
      <span class="section-tag">CONTACT</span>
      <h2>Let's Work Together</h2>
    </div>

    <div class="contact-grid">
      <div class="card">
        <h3>Get in Touch</h3>
        <p>
          Have a project idea or want to collaborate? Send a message and I'll
          get back to you soon.
        </p>

        <div class="contact-details">
          <div class="contact-item">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
              <polyline points="22,6 12,13 2,6"/>
            </svg>
            <span>bella.keilla7@gmail.com</span>
          </div>
          <div class="contact-item">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
              <circle cx="12" cy="10" r="3"/>
            </svg>
            <span>Kigali, Rwanda</span>
          </div>
        </div>

        <div class="about-buttons">
          <a href="mailto:bella.keilla7@gmail.com" class="primary-btn">Send Email</a>
        </div>
      </div>

      <form class="contact-form">
        <input type="text" name="name" placeholder="Your Name" required />
        <input type="email" name="email" placeholder="Your Email" required />
        <textarea name="message" rows="5" placeholder="Your Message" required></textarea>
        <button type="submit">Send Message</button>
      </form>
    </div>
  </section>
</template>

<style scoped>
.contact-details {
  display: flex;
  flex-direction: column;
  gap: 14px;
  margin: 20px 0;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 12px;
  color: var(--text-light);
  font-size: 0.95rem;
}

.contact-item svg {
  color: var(--accent);
  flex-shrink: 0;
}
</style>
