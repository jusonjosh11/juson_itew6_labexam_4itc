<template>
  <div class="home-wrapper">
    <!-- Animated Background -->
    <div class="animated-bg"></div>

    <!-- Floating Books -->
    <div class="floating-books">
      <span class="book book-1">📘</span>
      <span class="book book-2">📗</span>
      <span class="book book-3">📕</span>
      <span class="book book-4">📙</span>
      <span class="book book-5">📓</span>
      <span class="book book-6">📒</span>
    </div>

    <!-- HERO FULL SCREEN -->
    <section class="hero">
      <div class="hero-content">
        <div class="hero-badge">📚 Vue.js Student Project</div>

        <h1 class="hero-title">
          Student Info <span class="highlight">App</span>
        </h1>

        <p class="subtitle">
          A modern Vue.js web application demonstrating
          <b>components</b>, <b>props & state</b>, <b>routing</b>,
          and <b>API integration</b> using a clean professional green theme.
        </p>

        <div class="hero-actions">
          <router-link to="/students" class="cta-btn">
            👥 View Students
          </router-link>

          <a href="#features" class="secondary-btn">
            📌 View Features
          </a>
        </div>

        <div class="hero-stats">
          <div class="stat-box">
            <h3>2+</h3>
            <p>Pages</p>
          </div>

          <div class="stat-box">
            <h3>API</h3>
            <p>Fetch Data</p>
          </div>

          <div class="stat-box">
            <h3>Props</h3>
            <p>Dynamic UI</p>
          </div>

          <div class="stat-box">
            <h3>State</h3>
            <p>Reactive Data</p>
          </div>
        </div>

        <!-- Scroll Indicator -->
        <div class="scroll-indicator">
          <span>Scroll Down</span>
          <div class="scroll-arrow">⬇️</div>
        </div>
      </div>
    </section>

    <!-- FEATURES SECTION -->
    <section class="info" id="features">
      <h2 class="section-title">What This App Demonstrates</h2>
      <p class="section-subtitle">
        This project is built based on the required frontend fundamentals.
      </p>

      <div class="info-grid">
        <div class="info-card">
          <span class="icon">🧩</span>
          <h3>Component Usage</h3>
          <p>
            Organized Vue components such as
            <b>HeaderComponent</b> and <b>StudentComponent</b>
            to create reusable UI blocks.
          </p>
        </div>

        <div class="info-card">
          <span class="icon">📦</span>
          <h3>Props & State</h3>
          <p>
            Student details are passed through <b>props</b>, while Vue <b>state</b>
            manages dynamic UI updates and displayed content.
          </p>
        </div>

        <div class="info-card">
          <span class="icon">🛣️</span>
          <h3>Client-Side Routing</h3>
          <p>
            Uses <b>Vue Router</b> for smooth navigation between
            <b>Home</b> and <b>Students</b> pages without refreshing the browser.
          </p>
        </div>

        <div class="info-card">
          <span class="icon">🌐</span>
          <h3>API Integration</h3>
          <p>
            Fetches student/user data from a public API with proper
            <b>loading</b> indicators and <b>error handling</b>.
          </p>
        </div>

        <div class="info-card">
          <span class="icon">🎨</span>
          <h3>Modern UI Design</h3>
          <p>
            Designed with a professional green theme, card layouts,
            and smooth animations for a modern web experience.
          </p>
        </div>

        <div class="info-card">
          <span class="icon">📂</span>
          <h3>Proper Folder Structure</h3>
          <p>
            Files are organized into <b>components</b>, <b>pages</b>,
            and <b>router</b> directories for clean maintainable code.
          </p>
        </div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="footer">
      <p>📘 Student Info App | Built with Vue.js 💚</p>
    </footer>
  </div>
</template>

<style scoped>
/* MAIN WRAPPER */
.home-wrapper {
  position: relative;
  min-height: 100vh;
  overflow-x: hidden;
  background: #f1fff8;
}

/* Animated Background Gradient */
.animated-bg {
  position: absolute;
  inset: 0;
  background: linear-gradient(120deg, #d8fff0, #ffffff, #c8ffe6);
  background-size: 300% 300%;
  animation: gradientMove 10s ease infinite;
  z-index: 0;
}

@keyframes gradientMove {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 60%;
  }
  100% {
    background-position: 0% 50%;
  }
}

/* Floating Books */
.floating-books {
  position: absolute;
  inset: 0;
  z-index: 1;
  pointer-events: none;
  overflow: hidden;
}

.book {
  position: absolute;
  font-size: 42px;
  opacity: 0.25;
  animation: flyBooks 12s infinite linear;
}

/* Book Positions */
.book-1 {
  top: 15%;
  left: -10%;
  animation-delay: 0s;
}

.book-2 {
  top: 35%;
  left: -15%;
  animation-delay: 2s;
}

.book-3 {
  top: 55%;
  left: -20%;
  animation-delay: 4s;
}

.book-4 {
  top: 70%;
  left: -12%;
  animation-delay: 6s;
}

.book-5 {
  top: 25%;
  left: -18%;
  animation-delay: 8s;
}

.book-6 {
  top: 85%;
  left: -25%;
  animation-delay: 10s;
}

/* Flying animation */
@keyframes flyBooks {
  from {
    transform: translateX(0) translateY(0) rotate(0deg);
  }
  to {
    transform: translateX(140vw) translateY(-30px) rotate(25deg);
  }
}

/* HERO FULL SCREEN */
.hero {
  position: relative;
  z-index: 2;
  min-height: 100vh;
  width: 100%;

  display: flex;
  align-items: center;
  justify-content: center;

  padding: 80px 20px;
}

/* Hero Content */
.hero-content {
  width: 100%;
  max-width: 1200px;
  text-align: center;

  animation: fadeUp 1s ease;
}

/* Badge */
.hero-badge {
  display: inline-block;
  background: rgba(25, 184, 122, 0.15);
  color: #0f7a55;
  padding: 10px 18px;
  border-radius: 30px;
  font-size: 13px;
  font-weight: bold;
  margin-bottom: 18px;
  border: 1px solid rgba(25, 184, 122, 0.25);
}

/* Title */
.hero-title {
  font-size: 65px;
  font-weight: 900;
  color: #0f7a55;
  margin-bottom: 12px;
  letter-spacing: 1px;
}

.highlight {
  color: #19b87a;
}

/* Subtitle */
.subtitle {
  font-size: 18px;
  color: #444;
  max-width: 850px;
  margin: auto;
  margin-bottom: 35px;
  line-height: 1.7;
}

/* Buttons */
.hero-actions {
  display: flex;
  justify-content: center;
  gap: 15px;
  flex-wrap: wrap;
  margin-bottom: 45px;
}

/* CTA Button */
.cta-btn {
  display: inline-block;
  background: #19b87a;
  color: white;
  padding: 14px 34px;
  border-radius: 35px;
  font-weight: bold;
  transition: all 0.3s ease;
  box-shadow: 0 10px 25px rgba(25, 184, 122, 0.35);

  animation: pulseGlow 2.5s infinite ease-in-out;
}

.cta-btn:hover {
  background: #0f7a55;
  transform: translateY(-3px);
}

/* Glow animation */
@keyframes pulseGlow {
  0% {
    box-shadow: 0 10px 25px rgba(25, 184, 122, 0.35);
  }
  50% {
    box-shadow: 0 14px 35px rgba(25, 184, 122, 0.55);
  }
  100% {
    box-shadow: 0 10px 25px rgba(25, 184, 122, 0.35);
  }
}

/* Secondary Button */
.secondary-btn {
  display: inline-block;
  background: transparent;
  border: 2px solid #19b87a;
  color: #0f7a55;
  padding: 13px 32px;
  border-radius: 35px;
  font-weight: bold;
  transition: all 0.3s ease;
}

.secondary-btn:hover {
  background: #19b87a;
  color: white;
  transform: translateY(-3px);
}

/* Stats */
.hero-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
  gap: 18px;
  max-width: 900px;
  margin: auto;
  margin-top: 10px;
}

.stat-box {
  background: rgba(255, 255, 255, 0.75);
  backdrop-filter: blur(12px);
  border-radius: 18px;
  padding: 20px 14px;
  border: 1px solid rgba(25, 184, 122, 0.25);
  transition: 0.3s ease;
}

.stat-box:hover {
  transform: translateY(-6px);
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.12);
}

.stat-box h3 {
  font-size: 26px;
  margin: 0;
  color: #19b87a;
}

.stat-box p {
  margin: 5px 0 0;
  font-size: 14px;
  color: #333;
}

/* Scroll indicator */
.scroll-indicator {
  margin-top: 50px;
  font-size: 13px;
  color: #0f7a55;
  font-weight: bold;
  opacity: 0.85;
}

.scroll-arrow {
  margin-top: 10px;
  font-size: 18px;
  animation: bounce 1.4s infinite ease-in-out;
}

@keyframes bounce {
  0%,
  100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(8px);
  }
}

/* INFO SECTION */
.info {
  position: relative;
  z-index: 2;
  padding: 90px 20px;
  max-width: 1250px;
  margin: auto;
  text-align: center;
}

.section-title {
  font-size: 34px;
  color: #0f7a55;
  margin-bottom: 10px;
}

.section-subtitle {
  font-size: 15px;
  color: #555;
  margin-bottom: 40px;
}

/* Cards */
.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 22px;
}

.info-card {
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(12px);
  padding: 30px 22px;
  border-radius: 18px;
  border-top: 6px solid #19b87a;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
  transition: all 0.25s ease;
}

.info-card:hover {
  transform: translateY(-7px);
  box-shadow: 0 18px 35px rgba(0, 0, 0, 0.12);
}

.icon {
  font-size: 38px;
  display: block;
  margin-bottom: 12px;
}

.info-card h3 {
  color: #0f7a55;
  margin-bottom: 10px;
  font-size: 18px;
}

.info-card p {
  font-size: 14px;
  color: #333;
  line-height: 1.6;
}

/* Footer */
.footer {
  position: relative;
  z-index: 2;
  text-align: center;
  padding: 40px 20px;
  font-size: 14px;
  color: #555;
}

/* Fade animation */
@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(25px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Responsive */
@media (max-width: 600px) {
  .hero-title {
    font-size: 42px;
  }

  .subtitle {
    font-size: 15px;
  }

  .hero-actions {
    flex-direction: column;
  }

  .cta-btn,
  .secondary-btn {
    width: 100%;
    text-align: center;
  }
}
</style>
