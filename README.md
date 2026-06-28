# Modern 3D Portfolio with React Three Fiber

A cutting-edge interactive portfolio showcasing Muhammad Ashir Nauman's skills as a Computer Engineering Graduate specializing in Frontend & AI Solutions Development. Built with React, React Three Fiber, and Tailwind CSS.

## 🚀 Features

- **Interactive 3D Hero Section**: Geometric animations and particle systems using Three.js
- **Smooth Scroll Navigation**: Section-based navigation with elegant transitions
- **Project Showcase**: Interactive 3D cards for each featured project
- **Skills Visualization**: Animated skill bars and technology icons
- **Responsive Design**: Optimized for mobile, tablet, and desktop
- **Performance Optimized**: Lazy loading and efficient rendering
- **Modern Tech Stack**: React 18, React Three Fiber, Tailwind CSS, Vite

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI Library
- **React Three Fiber** - React renderer for Three.js
- **Three.js** - 3D graphics library
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Smooth animations
- **Vite** - Fast build tool and dev server

### Development Tools
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Git** - Version control
- **npm** - Package management

## 📁 Project Structure

```
portfolio/
├── public/
│   ├── models/          # 3D models (GLTF/OBJ)
│   └── textures/        # Texture assets
├── src/
│   ├── components/
│   │   ├── Hero/         # 3D hero section
│   │   ├── About/        # About/bio section
│   │   ├── Skills/       # Skills visualization
│   │   ├── Projects/     # Project showcase
│   │   ├── Contact/      # Contact form
│   │   └── Footer/       # Footer section
│   ├── hooks/            # Custom React hooks
│   ├── utils/            # Utility functions
│   ├── App.jsx           # Main app component
│   ├── main.jsx          # Entry point
│   └── index.css         # Global styles
├── package.json
├── vite.config.js
├── tailwind.config.js
└── README.md
```

## 🔧 Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/portfolio-3d.git
cd portfolio-3d
```

2. **Install dependencies**
```bash
npm install
```

3. **Start development server**
```bash
npm run dev
```

4. **Build for production**
```bash
npm run build
```

## 🎨 Components Overview

### Hero Section (`src/components/Hero/`)
- Interactive 3D background with floating geometric shapes
- Animated particle system
- Responsive headline and call-to-action buttons
- Scroll-triggered animations

### About Section (`src/components/About/`)
- Professional bio and summary
- Timeline of experience
- Skills icons with hover effects
- Responsive layout with smooth transitions

### Skills Section (`src/components/Skills/`)
- Interactive skill bars with progress animations
- Technology logos with hover tooltips
- Categorized skill groups (Frontend, Backend, AI, etc.)
- Responsive grid layout

### Projects Section (`src/components/Projects/`)
- 3D card carousel for project showcase
- Each card shows project details on hover/click
- Live demo and GitHub buttons
- Filterable by category (All, AI, Web, Mobile)

### Contact Section (`src/components/Contact/`)
- Professional contact form
- Social media links with hover animations
- Email and phone contact options
- Responsive form validation

## 💡 Customization

### Color Theme
Edit `tailwind.config.js` to modify the color palette:
```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#0ea5e9',    // Sky blue
        secondary: '#64748b',  // Slate gray
        accent: '#f59e0b',     // Amber
      }
    }
  }
}
```

### 3D Assets
Add your 3D models to `public/models/`:
- Supported formats: .glb, .gltf, .obj, .fbx
- Optimize models for web use (<5MB each recommended)

## 📱 Responsive Breakpoints

- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## ⚡ Performance Optimization

- **Code Splitting**: Dynamic imports for heavy components
- **Lazy Loading**: Images and 3D models load on demand
- **Texture Optimization**: Compressed textures for 3D assets
- **Animation Efficiency**: RequestAnimationFrame for smooth 60fps
- **Bundle Analysis**: Built-in with Vite for size monitoring

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Muhammad Ashir Nauman**
- Computer Engineering Graduate | Frontend & AI Solutions Developer
- Email: muhammadashirnoman@gmail.com
- LinkedIn: [linkedin.com/in/muhammad-ashirnoman-5224b3245](https://linkedin.com/in/muhammad-ashirnoman-5224b3245)
- GitHub: [github.com/ashirnoman00](https://github.com/ashirnoman00)

## 🙏 Acknowledgments

- [React Three Fiber Documentation](https://docs.pmnd.rs/react-three-fiber)
- [Three.js Examples](https://threejs.org/examples/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Framer Motion](https://www.framer.com/motion/)
- Vite React Template