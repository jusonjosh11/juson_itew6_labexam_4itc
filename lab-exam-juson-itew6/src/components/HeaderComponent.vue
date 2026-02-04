<template>
  <header class="header">
    <div class="header-container">
      <div class="logo">
        <h2>🌿 Student Info App</h2>
      </div>

      <nav class="nav-links">
        <router-link to="/" class="nav-item" active-class="active" exact>
          Home
        </router-link>

        <router-link to="/students" class="nav-item" active-class="active">
          Students
        </router-link>
      </nav>
    </div>
  </header>
</template>

<style scoped>
/* Main Header Full Width */
.header {
  width: 100%;
  background: linear-gradient(135deg, #0f9b0f, #00b09b);
  padding: 0;
  margin: 0;

  border-radius: 0px; /* remove rounded edges para full top look */
  box-shadow: 0px 8px 25px rgba(0, 176, 155, 0.35);

  animation: slideDown 0.7s ease;

  position: sticky; /* makes it stay on top while scrolling */
  top: 0;
  z-index: 1000;
}

/* Container inside header */
.header-container {
  max-width: 1200px;
  margin: auto;
  padding: 15px 40px;

  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Logo */
.logo h2 {
  color: white;
  font-size: 20px;
  font-weight: bold;
  letter-spacing: 1px;
}

/* Navigation */
.nav-links {
  display: flex;
  gap: 18px;
}

/* Link Design */
.nav-item {
  text-decoration: none;
  color: white;
  font-size: 16px;
  font-weight: 500;

  padding: 9px 16px;
  border-radius: 10px;

  transition: all 0.3s ease;
}

/* Hover effect */
.nav-item:hover {
  background: rgba(255, 255, 255, 0.18);
  transform: translateY(-2px);
  box-shadow: 0px 6px 15px rgba(0, 0, 0, 0.15);
}

/* Active Route */
.active {
  background: white;
  color: #0f9b0f;
  font-weight: bold;
  box-shadow: 0px 6px 18px rgba(255, 255, 255, 0.4);
}

/* Animation */
@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-25px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Responsive */
@media (max-width: 600px) {
  .header-container {
    flex-direction: column;
    gap: 12px;
    padding: 20px;
  }

  .nav-links {
    width: 100%;
    justify-content: center;
  }
}
</style>
