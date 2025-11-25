<template>
  <section id="skills" class="section skills">
    <h2 class="section-title">Skills & Technologies</h2>
    
    <div class="skills-container">
      <div class="skills-category" v-for="category in skillCategories" :key="category.title">
        <h3 class="category-title">
          <span class="category-icon">{{ category.icon }}</span>
          {{ category.title }}
        </h3>
        <div class="skills-grid">
          <div 
            class="skill-item card" 
            v-for="skill in category.skills" 
            :key="skill.name"
          >
            <div class="skill-icon">{{ skill.icon }}</div>
            <div class="skill-info">
              <span class="skill-name">{{ skill.name }}</span>
              <div class="skill-bar">
                <div 
                  class="skill-progress" 
                  :style="{ width: skill.level + '%' }"
                ></div>
              </div>
            </div>
            <span class="skill-level">{{ skill.level }}%</span>
          </div>
        </div>
      </div>
    </div>
    
    <div class="tech-marquee">
      <div class="marquee-content">
        <span v-for="(tech, index) in techStack" :key="index" class="tech-item">
          {{ tech }}
        </span>
        <span v-for="(tech, index) in techStack" :key="'dup-' + index" class="tech-item">
          {{ tech }}
        </span>
      </div>
    </div>
  </section>
</template>

<script setup>
const skillCategories = [
  {
    title: 'Frontend',
    icon: '🎨',
    skills: [
      { name: 'HTML5/CSS3', icon: '📄', level: 95 },
      { name: 'JavaScript', icon: '⚡', level: 90 },
      { name: 'Vue.js', icon: '💚', level: 85 },
      { name: 'React', icon: '⚛️', level: 80 },
      { name: 'TypeScript', icon: '📘', level: 75 }
    ]
  },
  {
    title: 'Backend',
    icon: '⚙️',
    skills: [
      { name: 'Node.js', icon: '🟢', level: 85 },
      { name: 'Python', icon: '🐍', level: 80 },
      { name: 'SQL/NoSQL', icon: '🗃️', level: 75 },
      { name: 'REST APIs', icon: '🔗', level: 90 },
      { name: 'GraphQL', icon: '◈', level: 70 }
    ]
  },
  {
    title: 'Tools & Other',
    icon: '🛠️',
    skills: [
      { name: 'Git/GitHub', icon: '📁', level: 90 },
      { name: 'Docker', icon: '🐳', level: 75 },
      { name: 'AWS/Cloud', icon: '☁️', level: 70 },
      { name: 'CI/CD', icon: '🔄', level: 80 },
      { name: 'Linux', icon: '🐧', level: 85 }
    ]
  }
]

const techStack = [
  'Vue.js', 'React', 'Node.js', 'TypeScript', 'Python', 
  'Docker', 'AWS', 'MongoDB', 'PostgreSQL', 'GraphQL',
  'Tailwind CSS', 'Sass', 'Git', 'Figma', 'Linux'
]
</script>

<style scoped>
.skills {
  background: linear-gradient(180deg, transparent 0%, rgba(0, 212, 255, 0.02) 50%, transparent 100%);
}

.skills-container {
  display: grid;
  gap: 50px;
}

.skills-category {
  position: relative;
}

.category-title {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 25px;
  font-size: 1.3rem;
  color: var(--text-primary);
}

.category-icon {
  font-size: 1.5rem;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
}

.skill-item {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 20px;
}

.skill-icon {
  font-size: 1.5rem;
  width: 40px;
  text-align: center;
}

.skill-info {
  flex: 1;
}

.skill-name {
  display: block;
  font-family: 'Orbitron', sans-serif;
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--text-primary);
  margin-bottom: 8px;
}

.skill-bar {
  height: 6px;
  background: var(--bg-secondary);
  border-radius: 3px;
  overflow: hidden;
  position: relative;
}

.skill-progress {
  height: 100%;
  background: linear-gradient(90deg, var(--cyber-secondary), var(--cyber-primary));
  border-radius: 3px;
  position: relative;
  transition: width 1s ease;
  box-shadow: 0 0 10px var(--cyber-glow);
}

.skill-progress::after {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 10px;
  height: 100%;
  background: var(--cyber-accent);
  filter: blur(3px);
}

.skill-level {
  font-family: 'Orbitron', sans-serif;
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--cyber-primary);
  min-width: 45px;
  text-align: right;
}

/* Tech Marquee */
.tech-marquee {
  margin-top: 60px;
  padding: 20px 0;
  border-top: 1px solid var(--border-color);
  border-bottom: 1px solid var(--border-color);
  overflow: hidden;
}

.marquee-content {
  display: flex;
  gap: 40px;
  animation: marquee 30s linear infinite;
}

@media (prefers-reduced-motion: reduce) {
  .marquee-content {
    animation: none;
  }
}

.tech-item {
  font-family: 'Orbitron', sans-serif;
  font-size: 0.9rem;
  color: var(--text-muted);
  white-space: nowrap;
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

.tech-item::before {
  content: '//';
  color: var(--cyber-primary);
  margin-right: 10px;
}

@keyframes marquee {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

@media (max-width: 768px) {
  .skills-grid {
    grid-template-columns: 1fr;
  }
}
</style>
