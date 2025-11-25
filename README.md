# Portfolio Website

A modern, cyber-themed portfolio website built with Vue 3 and Vite.

## Features

- 🎨 Cyber/futuristic design with blue color scheme
- 📱 Fully responsive layout
- ⚡ Built with Vue 3 and Vite for optimal performance
- 🎭 Smooth animations and transitions
- 📝 Sections: Hero, About, Skills, Projects, Contact, Footer

## Tech Stack

- **Vue 3** - Progressive JavaScript Framework
- **Vite** - Next Generation Frontend Tooling
- **CSS3** - Custom styling with CSS variables

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Project Structure

```
src/
├── components/
│   ├── NavHeader.vue      # Navigation header
│   ├── HeroSection.vue    # Hero/landing section
│   ├── AboutSection.vue   # About me section
│   ├── SkillsSection.vue  # Skills & technologies
│   ├── ProjectsSection.vue # Projects showcase
│   ├── ContactSection.vue # Contact form
│   └── FooterSection.vue  # Footer
├── assets/                # Static assets
├── App.vue               # Root component
├── main.js              # Application entry point
└── style.css            # Global styles
```

## Customization

### Colors

The color scheme can be customized in `src/style.css`:

```css
:root {
  --cyber-primary: #00d4ff;
  --cyber-secondary: #0077ff;
  --cyber-accent: #00ffff;
  /* ... more color variables */
}
```

### Content

Update the content in each component file to personalize your portfolio:

- `HeroSection.vue` - Your name, title, and introduction
- `AboutSection.vue` - Your bio and statistics
- `SkillsSection.vue` - Your skills and technologies
- `ProjectsSection.vue` - Your projects
- `ContactSection.vue` - Your contact information

## License

MIT License
