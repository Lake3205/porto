<template>
  <section id="projects" class="section projects">
    <h2 class="section-title">Featured Projects</h2>
    
    <div class="projects-filter">
      <button 
        v-for="filter in filters" 
        :key="filter"
        class="filter-btn"
        :class="{ active: activeFilter === filter }"
        @click="activeFilter = filter"
      >
        {{ filter }}
      </button>
    </div>
    
    <div class="projects-grid">
      <article 
        class="project-card card cyber-corner" 
        v-for="project in filteredProjects" 
        :key="project.id"
      >
        <div class="project-image">
          <div class="image-placeholder">
            <span class="project-icon">{{ project.icon }}</span>
          </div>
          <div class="project-overlay">
            <a href="#" class="overlay-btn">View Project</a>
            <a href="#" class="overlay-btn">Source Code</a>
          </div>
        </div>
        
        <div class="project-content">
          <span class="project-category">{{ project.category }}</span>
          <h3 class="project-title">{{ project.title }}</h3>
          <p class="project-description">{{ project.description }}</p>
          
          <div class="project-tech">
            <span 
              class="tech-tag" 
              v-for="tech in project.technologies" 
              :key="tech"
            >
              {{ tech }}
            </span>
          </div>
        </div>
        
        <div class="project-footer">
          <div class="project-stats">
            <span>⭐ {{ project.stars }}</span>
            <span>🔀 {{ project.forks }}</span>
          </div>
          <span class="project-year">{{ project.year }}</span>
        </div>
      </article>
    </div>
    
    <div class="projects-cta">
      <a href="#" class="btn">View All Projects</a>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const filters = ['All', 'Web', 'Mobile', 'Backend', 'Other']
const activeFilter = ref('All')

const projects = [
  {
    id: 1,
    title: 'E-Commerce Platform',
    description: 'A full-stack e-commerce solution with real-time inventory management and AI-powered recommendations.',
    category: 'Web',
    icon: '🛒',
    technologies: ['Vue.js', 'Node.js', 'MongoDB', 'Stripe'],
    stars: 124,
    forks: 45,
    year: 2024
  },
  {
    id: 2,
    title: 'Task Management App',
    description: 'Cross-platform mobile application for team collaboration with real-time sync and offline support.',
    category: 'Mobile',
    icon: '📱',
    technologies: ['React Native', 'Firebase', 'Redux'],
    stars: 89,
    forks: 23,
    year: 2024
  },
  {
    id: 3,
    title: 'API Gateway Service',
    description: 'Scalable microservices architecture with load balancing, rate limiting, and comprehensive logging.',
    category: 'Backend',
    icon: '⚙️',
    technologies: ['Python', 'FastAPI', 'Docker', 'Redis'],
    stars: 156,
    forks: 67,
    year: 2023
  },
  {
    id: 4,
    title: 'Analytics Dashboard',
    description: 'Real-time data visualization dashboard with customizable widgets and advanced filtering.',
    category: 'Web',
    icon: '📊',
    technologies: ['React', 'D3.js', 'GraphQL', 'PostgreSQL'],
    stars: 98,
    forks: 34,
    year: 2023
  },
  {
    id: 5,
    title: 'IoT Control System',
    description: 'Smart home automation platform with voice control and machine learning capabilities.',
    category: 'Other',
    icon: '🏠',
    technologies: ['Python', 'MQTT', 'TensorFlow', 'Raspberry Pi'],
    stars: 76,
    forks: 28,
    year: 2023
  },
  {
    id: 6,
    title: 'Blockchain Wallet',
    description: 'Secure cryptocurrency wallet with multi-chain support and DeFi integration.',
    category: 'Web',
    icon: '💰',
    technologies: ['TypeScript', 'Web3.js', 'Solidity', 'React'],
    stars: 112,
    forks: 52,
    year: 2024
  }
]

const filteredProjects = computed(() => {
  if (activeFilter.value === 'All') {
    return projects
  }
  return projects.filter(p => p.category === activeFilter.value)
})
</script>

<style scoped>
.projects {
  background: linear-gradient(180deg, transparent 0%, rgba(0, 119, 255, 0.02) 50%, transparent 100%);
}

.projects-filter {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-bottom: 50px;
  flex-wrap: wrap;
}

.filter-btn {
  font-family: 'Orbitron', sans-serif;
  font-size: 0.85rem;
  padding: 10px 25px;
  background: transparent;
  border: 1px solid var(--border-color);
  color: var(--text-secondary);
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.filter-btn:hover {
  border-color: var(--cyber-primary);
  color: var(--cyber-primary);
}

.filter-btn.active {
  background: rgba(0, 212, 255, 0.1);
  border-color: var(--cyber-primary);
  color: var(--cyber-primary);
  box-shadow: 0 0 15px rgba(0, 212, 255, 0.2);
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(380px, 1fr));
  gap: 30px;
}

.project-card {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  padding: 0;
}

.project-image {
  position: relative;
  height: 200px;
  overflow: hidden;
}

.project-image .image-placeholder {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--cyber-blue-dark) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.project-icon {
  font-size: 4rem;
  opacity: 0.5;
}

.project-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(10, 14, 23, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.project-card:hover .project-overlay {
  opacity: 1;
}

.overlay-btn {
  padding: 10px 20px;
  border: 1px solid var(--cyber-primary);
  color: var(--cyber-primary);
  font-family: 'Orbitron', sans-serif;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  transition: all 0.3s ease;
}

.overlay-btn:hover {
  background: var(--cyber-primary);
  color: var(--cyber-dark);
}

.project-content {
  flex: 1;
  padding: 25px;
}

.project-category {
  font-family: 'Orbitron', sans-serif;
  font-size: 0.7rem;
  color: var(--cyber-primary);
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

.project-title {
  font-size: 1.3rem;
  margin: 10px 0 15px;
  color: var(--text-primary);
}

.project-description {
  font-size: 0.95rem;
  line-height: 1.6;
  margin-bottom: 20px;
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tech-tag {
  font-size: 0.75rem;
  padding: 5px 12px;
  background: rgba(0, 212, 255, 0.1);
  border: 1px solid var(--border-color);
  color: var(--cyber-primary);
  font-family: 'Rajdhani', sans-serif;
  font-weight: 500;
}

.project-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 25px;
  border-top: 1px solid var(--border-color);
  background: rgba(0, 0, 0, 0.2);
}

.project-stats {
  display: flex;
  gap: 15px;
  font-size: 0.85rem;
  color: var(--text-muted);
}

.project-year {
  font-family: 'Orbitron', sans-serif;
  font-size: 0.8rem;
  color: var(--text-muted);
}

.projects-cta {
  text-align: center;
  margin-top: 50px;
}

@media (max-width: 480px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
  
  .filter-btn {
    padding: 8px 15px;
    font-size: 0.75rem;
  }
}
</style>
