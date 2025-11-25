<template>
  <section id="home" class="hero">
    <div class="hero-content">
      <div class="hero-glitch" data-text="DEVELOPER">DEVELOPER</div>
      <h1 class="hero-title">
        <span class="hero-greeting">Hello, I'm</span>
        <span class="hero-name glow-text">CYBER DEV</span>
      </h1>
      <p class="hero-subtitle">
        Full Stack Developer | UI/UX Designer | Tech Enthusiast
      </p>
      <div class="hero-description">
        <p>Building the future, one line of code at a time.</p>
        <p>Specializing in modern web technologies and digital experiences.</p>
      </div>
      <div class="hero-cta">
        <a href="#projects" class="btn btn-primary">View Projects</a>
        <a href="#contact" class="btn">Contact Me</a>
      </div>
    </div>
    
    <div class="hero-visual">
      <div class="cyber-circle"></div>
      <div class="cyber-ring"></div>
      <div class="cyber-ring cyber-ring-2"></div>
      <div class="floating-code">
        <span>&lt;code&gt;</span>
        <span>{ future }</span>
        <span>&lt;/code&gt;</span>
      </div>
    </div>
    
    <div class="scroll-indicator">
      <div class="scroll-line"></div>
      <span>Scroll</span>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  padding: 120px 20px 80px;
  overflow: hidden;
}

.hero-content {
  max-width: 800px;
  text-align: center;
  z-index: 2;
}

.hero-glitch {
  font-family: 'Orbitron', sans-serif;
  font-size: clamp(0.8rem, 2vw, 1.2rem);
  font-weight: 400;
  letter-spacing: 0.5em;
  color: var(--cyber-primary);
  margin-bottom: 20px;
  position: relative;
  animation: glitch 3s infinite;
}

.hero-glitch::before,
.hero-glitch::after {
  content: attr(data-text);
  position: absolute;
  left: 0;
  width: 100%;
}

.hero-glitch::before {
  animation: glitch-1 2s infinite;
  clip-path: polygon(0 0, 100% 0, 100% 45%, 0 45%);
  transform: translateX(-2px);
  color: var(--cyber-accent);
}

.hero-glitch::after {
  animation: glitch-2 2s infinite;
  clip-path: polygon(0 55%, 100% 55%, 100% 100%, 0 100%);
  transform: translateX(2px);
  color: var(--cyber-secondary);
}

@keyframes glitch {
  0%, 90%, 100% { opacity: 1; }
  91%, 93%, 95%, 97% { opacity: 0.8; }
}

@keyframes glitch-1 {
  0%, 100% { transform: translateX(0); }
  20% { transform: translateX(-3px); }
  40% { transform: translateX(3px); }
  60% { transform: translateX(-2px); }
  80% { transform: translateX(2px); }
}

@keyframes glitch-2 {
  0%, 100% { transform: translateX(0); }
  20% { transform: translateX(3px); }
  40% { transform: translateX(-3px); }
  60% { transform: translateX(2px); }
  80% { transform: translateX(-2px); }
}

.hero-title {
  margin-bottom: 25px;
}

.hero-greeting {
  display: block;
  font-size: clamp(1rem, 2.5vw, 1.5rem);
  font-weight: 400;
  color: var(--text-secondary);
  margin-bottom: 10px;
}

.hero-name {
  display: block;
  font-size: clamp(2.5rem, 6vw, 5rem);
  color: var(--cyber-primary);
}

.hero-subtitle {
  font-family: 'Orbitron', sans-serif;
  font-size: clamp(0.9rem, 1.5vw, 1.1rem);
  color: var(--text-muted);
  letter-spacing: 0.1em;
  margin-bottom: 30px;
}

.hero-description {
  margin-bottom: 40px;
}

.hero-description p {
  font-size: 1.2rem;
  margin-bottom: 10px;
}

.hero-cta {
  display: flex;
  gap: 20px;
  justify-content: center;
  flex-wrap: wrap;
}

/* Hero Visual */
.hero-visual {
  position: absolute;
  top: 50%;
  right: 10%;
  transform: translateY(-50%);
  width: 400px;
  height: 400px;
  opacity: 0.3;
  pointer-events: none;
}

.cyber-circle {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 200px;
  height: 200px;
  border: 2px solid var(--cyber-primary);
  border-radius: 50%;
  animation: pulse 3s infinite;
}

.cyber-ring {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 300px;
  height: 300px;
  border: 1px solid var(--cyber-secondary);
  border-radius: 50%;
  animation: rotate 20s linear infinite;
}

.cyber-ring::before {
  content: '';
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 10px;
  height: 10px;
  background: var(--cyber-primary);
  border-radius: 50%;
  box-shadow: 0 0 20px var(--cyber-glow);
}

.cyber-ring-2 {
  width: 350px;
  height: 350px;
  animation: rotate 25s linear infinite reverse;
  border-color: var(--cyber-accent);
  opacity: 0.5;
}

@keyframes pulse {
  0%, 100% { 
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.5;
  }
  50% { 
    transform: translate(-50%, -50%) scale(1.1);
    opacity: 0.8;
  }
}

@keyframes rotate {
  from { transform: translate(-50%, -50%) rotate(0deg); }
  to { transform: translate(-50%, -50%) rotate(360deg); }
}

.floating-code {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-family: 'Orbitron', sans-serif;
  font-size: 1rem;
  color: var(--cyber-primary);
  text-align: center;
  animation: float 4s ease-in-out infinite;
}

.floating-code span {
  display: block;
  margin: 5px 0;
}

@keyframes float {
  0%, 100% { transform: translate(-50%, -50%) translateY(0); }
  50% { transform: translate(-50%, -50%) translateY(-20px); }
}

/* Scroll Indicator */
.scroll-indicator {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  color: var(--text-muted);
  font-size: 0.8rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

.scroll-line {
  width: 1px;
  height: 50px;
  background: linear-gradient(to bottom, var(--cyber-primary), transparent);
  animation: scroll-pulse 2s infinite;
}

@keyframes scroll-pulse {
  0%, 100% { opacity: 0.3; height: 50px; }
  50% { opacity: 1; height: 70px; }
}

@media (max-width: 1024px) {
  .hero-visual {
    opacity: 0.15;
    right: 5%;
  }
}

@media (max-width: 768px) {
  .hero-visual {
    display: none;
  }
  
  .hero-cta {
    flex-direction: column;
    align-items: center;
  }
  
  .hero-cta .btn {
    width: 200px;
    text-align: center;
  }
}
</style>
