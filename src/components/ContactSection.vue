<template>
  <section id="contact" class="section contact">
    <h2 class="section-title">Get In Touch</h2>
    
    <div class="contact-container">
      <div class="contact-info">
        <div class="info-header">
          <h3>Let's Connect</h3>
          <p>
            Have a project in mind or just want to chat? I'm always open to discussing 
            new opportunities and ideas. Feel free to reach out!
          </p>
        </div>
        
        <div class="contact-details">
          <div class="contact-item" v-for="item in contactInfo" :key="item.label">
            <span class="contact-icon">{{ item.icon }}</span>
            <div class="contact-text">
              <span class="contact-label">{{ item.label }}</span>
              <span class="contact-value">{{ item.value }}</span>
            </div>
          </div>
        </div>
        
        <div class="social-links">
          <a 
            v-for="social in socialLinks" 
            :key="social.name"
            :href="social.url"
            class="social-link"
            :title="social.name"
          >
            {{ social.icon }}
          </a>
        </div>
        
        <div class="terminal-box">
          <div class="terminal-header">
            <span class="terminal-dot"></span>
            <span class="terminal-dot"></span>
            <span class="terminal-dot"></span>
            <span class="terminal-title">terminal</span>
          </div>
          <div class="terminal-body">
            <p><span class="terminal-prompt">$</span> status --availability</p>
            <p class="terminal-output">→ Open to new opportunities</p>
            <p><span class="terminal-prompt">$</span> response-time</p>
            <p class="terminal-output">→ Usually within 24 hours</p>
            <p><span class="terminal-prompt">$</span> _<span class="cursor"></span></p>
          </div>
        </div>
      </div>
      
      <div class="contact-form-wrapper">
        <form 
          class="contact-form card cyber-corner" 
          @submit.prevent="handleSubmit"
          aria-labelledby="contact-form-title"
        >
          <h3 id="contact-form-title" class="visually-hidden">Contact Form</h3>
          <div class="form-group">
            <label for="name">Name</label>
            <input 
              type="text" 
              id="name" 
              v-model="form.name"
              placeholder="Enter your name"
              required
              aria-required="true"
            />
          </div>
          
          <div class="form-group">
            <label for="email">Email</label>
            <input 
              type="email" 
              id="email" 
              v-model="form.email"
              placeholder="Enter your email"
              required
              aria-required="true"
            />
          </div>
          
          <div class="form-group">
            <label for="subject">Subject</label>
            <input 
              type="text" 
              id="subject" 
              v-model="form.subject"
              placeholder="What's this about?"
            />
          </div>
          
          <div class="form-group">
            <label for="message">Message</label>
            <textarea 
              id="message" 
              v-model="form.message"
              placeholder="Your message here..."
              rows="5"
              required
              aria-required="true"
            ></textarea>
          </div>
          
          <button type="submit" class="btn btn-primary submit-btn">
            <span>Send Message</span>
            <span class="btn-icon">→</span>
          </button>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const contactInfo = [
  { icon: '📧', label: 'Email', value: 'hello@cyberdev.com' },
  { icon: '📍', label: 'Location', value: 'Digital Realm, Internet' },
  { icon: '🕐', label: 'Timezone', value: 'UTC+0 (Flexible)' }
]

const socialLinks = [
  { name: 'GitHub', icon: '📁', url: '#' },
  { name: 'LinkedIn', icon: '💼', url: '#' },
  { name: 'Twitter', icon: '🐦', url: '#' },
  { name: 'Discord', icon: '💬', url: '#' }
]

const handleSubmit = () => {
  console.log('Form submitted:', form.value)
  // Handle form submission here
  alert('Message sent! (Demo only)')
  form.value = { name: '', email: '', subject: '', message: '' }
}
</script>

<style scoped>
.contact {
  background: linear-gradient(180deg, transparent 0%, rgba(0, 212, 255, 0.02) 50%, transparent 100%);
}

.contact-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: start;
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.info-header h3 {
  font-size: 1.8rem;
  margin-bottom: 15px;
  color: var(--text-primary);
}

.info-header p {
  font-size: 1.1rem;
  line-height: 1.7;
}

.contact-details {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 15px;
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  transition: all 0.3s ease;
}

.contact-item:hover {
  border-color: var(--cyber-primary);
  box-shadow: 0 0 15px rgba(0, 212, 255, 0.1);
}

.contact-icon {
  font-size: 1.5rem;
  width: 40px;
  text-align: center;
}

.contact-label {
  display: block;
  font-size: 0.75rem;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

.contact-value {
  display: block;
  font-size: 1rem;
  color: var(--text-primary);
  margin-top: 3px;
}

.social-links {
  display: flex;
  gap: 15px;
}

.social-link {
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.3rem;
  border: 1px solid var(--border-color);
  transition: all 0.3s ease;
}

.social-link:hover {
  border-color: var(--cyber-primary);
  background: rgba(0, 212, 255, 0.1);
  box-shadow: 0 0 20px rgba(0, 212, 255, 0.2);
  transform: translateY(-3px);
}

/* Terminal Box */
.terminal-box {
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  overflow: hidden;
}

.terminal-header {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 15px;
  background: rgba(0, 0, 0, 0.3);
  border-bottom: 1px solid var(--border-color);
}

.terminal-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--text-muted);
}

.terminal-dot:nth-child(1) { background: #ff5f56; }
.terminal-dot:nth-child(2) { background: #ffbd2e; }
.terminal-dot:nth-child(3) { background: #27ca40; }

.terminal-title {
  margin-left: auto;
  font-size: 0.75rem;
  color: var(--text-muted);
}

.terminal-body {
  padding: 20px;
  font-family: 'Courier New', monospace;
  font-size: 0.9rem;
}

.terminal-body p {
  margin-bottom: 10px;
  color: var(--text-secondary);
}

.terminal-prompt {
  color: var(--cyber-primary);
  margin-right: 10px;
}

.terminal-output {
  color: var(--text-muted);
  margin-left: 20px;
}

.cursor {
  display: inline-block;
  width: 8px;
  height: 16px;
  background: var(--cyber-primary);
  animation: blink 1s infinite;
  vertical-align: middle;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

/* Contact Form */
.contact-form {
  padding: 40px;
  display: flex;
  flex-direction: column;
  gap: 25px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group label {
  font-family: 'Orbitron', sans-serif;
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--text-primary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.form-group input,
.form-group textarea {
  padding: 15px;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  font-family: 'Rajdhani', sans-serif;
  font-size: 1rem;
  transition: all 0.3s ease;
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: var(--text-muted);
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--cyber-primary);
  box-shadow: 0 0 15px rgba(0, 212, 255, 0.2);
}

.form-group textarea {
  resize: vertical;
  min-height: 120px;
}

.submit-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  width: 100%;
  padding: 15px 30px;
}

.btn-icon {
  transition: transform 0.3s ease;
}

.submit-btn:hover .btn-icon {
  transform: translateX(5px);
}

@media (max-width: 1024px) {
  .contact-container {
    grid-template-columns: 1fr;
    gap: 40px;
  }
}

@media (max-width: 480px) {
  .contact-form {
    padding: 25px;
  }
}

.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
</style>
