<template>
  <section id="testimonials" class="testimonials fade-in">
    <div class="testimonials-inner">
      <div class="section-header">
        <span class="section-tag">TESTIMONIALS</span>
        <h2>What People Say</h2>
      </div>

      <div class="testimonials-grid">
        <div class="testimonial-card" style="--i:1">
          <div class="stars">&starf;&starf;&starf;&starf;&starf;</div>
          <p>
            Bella is a talented developer with a great eye for design.
            She built a clean, responsive site that exceeded our expectations.
          </p>
          <div class="author">
            <div class="avatar">JM</div>
            <div>
              <h3>Jean Marie</h3>
              <span>Project Lead</span>
            </div>
          </div>
        </div>

        <div class="testimonial-card" style="--i:2">
          <div class="stars">&starf;&starf;&starf;&starf;&starf;</div>
          <p>
            Working with Bella was a pleasure. She understood our vision
            and delivered a modern web application that works flawlessly.
          </p>
          <div class="author">
            <div class="avatar">AK</div>
            <div>
              <h3>Alice Kabera</h3>
              <span>Product Manager</span>
            </div>
          </div>
        </div>

        <div class="testimonial-card" style="--i:3">
          <div class="stars">&starf;&starf;&starf;&starf;&starf;</div>
          <p>
            Her attention to detail and passion for coding really shine
            through. I highly recommend her for any web development project.
          </p>
          <div class="author">
            <div class="avatar">DN</div>
            <div>
              <h3>David Niyonzima</h3>
              <span>Client</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.testimonial-card {
  animation: cardIn 0.5s ease backwards;
  animation-delay: calc(var(--i) * 0.1s);
}

@keyframes cardIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
