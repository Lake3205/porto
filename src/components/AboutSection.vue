<template>
  <section id="about" class="section about">
    <h2 class="section-title">About Me</h2>
    
    <div class="about-container">
      <div class="about-image">
        <div class="image-frame cyber-corner">
          <div class="image-placeholder" role="img" aria-label="Profile photo placeholder - add your photo here">
            <span class="avatar-icon" aria-hidden="true">👤</span>
            <span class="avatar-text">YOUR PHOTO</span>
          </div>
          <div class="image-glitch" aria-hidden="true"></div>
        </div>
        <div class="status-indicator">
          <span class="status-dot" aria-hidden="true"></span>
          <span>Available for hire</span>
        </div>
      </div>
      
      <div class="about-content">
        <div class="about-text">
          <p class="intro">
            Welcome to my digital space. I'm a passionate developer with a love for 
            creating innovative solutions and pushing the boundaries of what's possible 
            in the digital realm.
          </p>
          <p>
            With expertise in modern web technologies, I specialize in building 
            responsive, user-friendly applications that deliver exceptional experiences. 
            My approach combines clean code practices with creative problem-solving.
          </p>
          <p>
            When I'm not coding, you'll find me exploring new technologies, contributing 
            to open-source projects, or diving deep into the latest developments in AI 
            and cybersecurity.
          </p>
        </div>
        
        <div class="about-stats">
          <div class="stat-item" v-for="stat in stats" :key="stat.label">
            <span class="stat-number">{{ stat.value }}</span>
            <span class="stat-label">{{ stat.label }}</span>
          </div>
        </div>
        
        <div class="about-cta">
          <a href="#contact" class="btn btn-primary">Get In Touch</a>
          <a href="#" class="btn">Download CV</a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { value: '5+', label: 'Years Experience' },
  { value: '50+', label: 'Projects Completed' },
  { value: '30+', label: 'Happy Clients' },
  { value: '100%', label: 'Dedication' }
]
</script>

<style scoped>
.about {
  background: linear-gradient(180deg, transparent 0%, rgba(0, 119, 255, 0.02) 50%, transparent 100%);
}

.about-container {
  display: grid;
  grid-template-columns: 350px 1fr;
  gap: 60px;
  align-items: start;
}

.about-image {
  position: relative;
}

.image-frame {
  position: relative;
  padding: 10px;
  background: var(--bg-card);
  border: 1px solid var(--border-color);
}

.image-placeholder {
  width: 100%;
  aspect-ratio: 1;
  background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-primary) 100%);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 15px;
  border: 2px dashed var(--border-color);
}

.avatar-icon {
  font-size: 4rem;
  filter: grayscale(100%);
  opacity: 0.5;
}

.avatar-text {
  font-family: 'Orbitron', sans-serif;
  font-size: 0.8rem;
  color: var(--text-muted);
  letter-spacing: 0.1em;
}

.image-glitch {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(
    45deg,
    transparent 30%,
    rgba(0, 212, 255, 0.1) 50%,
    transparent 70%
  );
  animation: glitch-scan 5s infinite;
  pointer-events: none;
}

@keyframes glitch-scan {
  0%, 100% { transform: translateY(-100%); opacity: 0; }
  10%, 90% { opacity: 1; }
  50% { transform: translateY(100%); }
}

.status-indicator {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 20px;
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.status-dot {
  width: 10px;
  height: 10px;
  background: #00ff88;
  border-radius: 50%;
  box-shadow: 0 0 10px #00ff88;
  animation: blink 2s infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.about-content {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.about-text .intro {
  font-size: 1.3rem;
  color: var(--text-primary);
  margin-bottom: 20px;
}

.about-text p {
  margin-bottom: 15px;
  line-height: 1.8;
}

.about-stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  padding: 30px 0;
  border-top: 1px solid var(--border-color);
  border-bottom: 1px solid var(--border-color);
}

.stat-item {
  text-align: center;
}

.stat-number {
  display: block;
  font-family: 'Orbitron', sans-serif;
  font-size: 2rem;
  font-weight: 700;
  color: var(--cyber-primary);
  text-shadow: 0 0 20px var(--cyber-glow);
}

.stat-label {
  display: block;
  font-size: 0.85rem;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-top: 5px;
}

.about-cta {
  display: flex;
  gap: 20px;
}

@media (max-width: 1024px) {
  .about-container {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .about-image {
    max-width: 350px;
    margin: 0 auto;
  }
  
  .about-stats {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .about-stats {
    grid-template-columns: 1fr 1fr;
    gap: 15px;
  }
  
  .stat-number {
    font-size: 1.5rem;
  }
  
  .about-cta {
    flex-direction: column;
    align-items: center;
  }
  
  .about-cta .btn {
    width: 100%;
    max-width: 200px;
    text-align: center;
  }
}
</style>
