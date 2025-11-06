<template>
  <section class="hero">
    <div class="hero-content">
      <h1 class="hero-title">Ride The Infinity</h1>
      <h2 class="hero-subtitle">ANARGYA ITS EV TEAM</h2>
      <a href="#support" class="hero-button">Support Us</a>
    </div>
  </section>
</template>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;

  
  padding: 2rem;
  text-align: center;

  background-image: 
    linear-gradient(
      135deg, 
      hsla(160, 100%, 37%, 0.7),
      rgba(11, 11, 16, 0.9) 70%   
    ),
 
    url('/images/anargya.png'); 

  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.hero-content {
  max-width: 800px; 
  position: relative;
  z-index: 2;
}

.hero-title {
  font-size: 3rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: var(--color-heading);
  line-height: 1.2;
}

.hero-subtitle {
  font-size: 1.5rem;
  font-weight: 400;
  margin-bottom: 2rem;
  color: var(--color-text);
  letter-spacing: 0.1em;
}

.hero-button {
  display: inline-block;
  padding: 1rem 2.5rem;
  background-color: hsla(160, 100%, 37%, 1);
  color: white;
  text-decoration: none;
  border-radius: 4px;
  font-weight: 500;
  transition: background-color 0.3s;
}

.hero-button:hover {
  background-color: hsla(160, 100%, 32%, 1);
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 2rem;
  }
  
  .hero-subtitle {
    font-size: 1.2rem;
  }
  
  .hero-button {
    padding: 0.8rem 2rem;
    font-size: 0.9rem;
  }
}
</style>

