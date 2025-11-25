<template>
  <footer class="footer">
    <div class="footer-content">
      <div class="footer-main">
        <div class="footer-brand">
          <div class="logo">
            <span class="logo-text">&lt;/</span>
            <span class="logo-name">CYBER</span>
            <span class="logo-text">&gt;</span>
          </div>
          <p class="footer-tagline">
            Building digital experiences that push boundaries.
          </p>
        </div>
        
        <div class="footer-links">
          <div class="link-group">
            <h4>Navigation</h4>
            <ul>
              <li><a href="#home">Home</a></li>
              <li><a href="#about">About</a></li>
              <li><a href="#skills">Skills</a></li>
              <li><a href="#projects">Projects</a></li>
              <li><a href="#contact">Contact</a></li>
            </ul>
          </div>
          
          <div class="link-group">
            <h4>Connect</h4>
            <ul>
              <li><a href="#">GitHub</a></li>
              <li><a href="#">LinkedIn</a></li>
              <li><a href="#">Twitter</a></li>
              <li><a href="#">Discord</a></li>
            </ul>
          </div>
          
          <div class="link-group">
            <h4>Resources</h4>
            <ul>
              <li><a href="#">Blog</a></li>
              <li><a href="#">Resume</a></li>
              <li><a href="#">Uses</a></li>
              <li><a href="#">RSS</a></li>
            </ul>
          </div>
        </div>
      </div>
      
      <div class="footer-divider"></div>
      
      <div class="footer-bottom">
        <p class="copyright">
          &copy; {{ currentYear }} CYBER DEV. All rights reserved.
        </p>
        <p class="made-with">
          Made with <span class="heart">♥</span> and lots of <span class="coffee">☕</span>
        </p>
        <div class="footer-tech">
          <span>Built with Vue.js</span>
          <span class="separator">|</span>
          <span>Powered by Vite</span>
        </div>
      </div>
    </div>
    
    <div class="footer-glow"></div>
  </footer>
</template>

<script setup>
import { computed } from 'vue'

const currentYear = computed(() => new Date().getFullYear())
</script>

<style scoped>
.footer {
  position: relative;
  background: var(--bg-secondary);
  border-top: 1px solid var(--border-color);
  overflow: hidden;
}

.footer-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 60px 30px 30px;
}

.footer-main {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 60px;
  margin-bottom: 40px;
}

.footer-brand {
  max-width: 300px;
}

.logo {
  font-family: 'Orbitron', sans-serif;
  font-size: 1.5rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  gap: 2px;
  margin-bottom: 15px;
}

.logo-text {
  color: var(--cyber-primary);
  text-shadow: 0 0 10px var(--cyber-glow);
}

.logo-name {
  color: var(--text-primary);
}

.footer-tagline {
  font-size: 0.95rem;
  color: var(--text-muted);
  line-height: 1.6;
}

.footer-links {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 40px;
}

.link-group h4 {
  font-family: 'Orbitron', sans-serif;
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--cyber-primary);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 20px;
}

.link-group ul {
  list-style: none;
}

.link-group li {
  margin-bottom: 12px;
}

.link-group a {
  font-size: 0.9rem;
  color: var(--text-secondary);
  transition: all 0.3s ease;
  position: relative;
}

.link-group a::before {
  content: '→';
  position: absolute;
  left: -20px;
  opacity: 0;
  color: var(--cyber-primary);
  transition: all 0.3s ease;
}

.link-group a:hover {
  color: var(--cyber-primary);
  padding-left: 20px;
}

.link-group a:hover::before {
  opacity: 1;
  left: 0;
}

.footer-divider {
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--border-color), transparent);
  margin-bottom: 30px;
}

.footer-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}

.copyright {
  font-size: 0.85rem;
  color: var(--text-muted);
}

.made-with {
  font-size: 0.85rem;
  color: var(--text-muted);
}

.heart {
  color: #ff4757;
  animation: pulse 1s infinite;
}

.coffee {
  animation: wiggle 2s infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.2); }
}

@keyframes wiggle {
  0%, 100% { transform: rotate(0deg); }
  25% { transform: rotate(-5deg); }
  75% { transform: rotate(5deg); }
}

.footer-tech {
  display: flex;
  gap: 10px;
  font-size: 0.8rem;
  color: var(--text-muted);
}

.separator {
  color: var(--border-color);
}

.footer-glow {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 50%;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--cyber-primary), transparent);
  box-shadow: 0 0 30px var(--cyber-glow);
}

@media (max-width: 1024px) {
  .footer-main {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .footer-brand {
    max-width: 100%;
    text-align: center;
  }
  
  .logo {
    justify-content: center;
  }
}

@media (max-width: 768px) {
  .footer-links {
    grid-template-columns: 1fr;
    gap: 30px;
    text-align: center;
  }
  
  .link-group a:hover {
    padding-left: 0;
  }
  
  .link-group a::before {
    display: none;
  }
  
  .footer-bottom {
    flex-direction: column;
    text-align: center;
  }
}
</style>
