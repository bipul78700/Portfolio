# Modern Portfolio Website

A beautiful, responsive portfolio website built with HTML, CSS, and JavaScript. Features a modern design with smooth animations, mobile-first approach, and interactive elements.

## 🚀 Features

- **Responsive Design**: Works perfectly on all devices (desktop, tablet, mobile)
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: Hover effects, scroll animations, and smooth transitions
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Contact Form**: Functional contact form with validation
- **Smooth Scrolling**: Seamless navigation between sections
- **Performance Optimized**: Lightweight and fast loading

## 📁 File Structure

```
new_assigment/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🎨 Customization Guide

### 1. Personal Information

Update the following sections in `index.html`:

#### Hero Section
```html
<h1 class="hero-title">Hi, I'm <span class="highlight">Your Name</span></h1>
<p class="hero-subtitle">Full Stack Developer & Creative Problem Solver</p>
```

#### About Section
```html
<p>I'm a passionate developer with a love for creating meaningful digital experiences...</p>
```

#### Contact Information
```html
<span>your.email@example.com</span>
<span>+1 (555) 123-4567</span>
<span>Your City, Country</span>
```

### 2. Skills & Technologies

Modify the skills section in `index.html` to match your expertise:

```html
<div class="skill-item">
    <i class="fab fa-react"></i>
    <span>React</span>
</div>
```

Available Font Awesome icons: https://fontawesome.com/icons

### 3. Projects

Update the projects section with your actual projects:

```html
<div class="project-card">
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Project description...</p>
        <div class="project-tech">
            <span>Technology 1</span>
            <span>Technology 2</span>
        </div>
        <div class="project-links">
            <a href="your-demo-link" class="btn btn-small">Live Demo</a>
            <a href="your-github-link" class="btn btn-small btn-outline">GitHub</a>
        </div>
    </div>
</div>
```

### 4. Colors & Styling

Customize the color scheme in `styles.css`:

```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --accent-color: #ffd89b;
    --text-color: #2d3748;
    --light-bg: #f7fafc;
}
```

### 5. Images

Replace placeholder elements with your actual images:

```html
<!-- Replace this -->
<div class="profile-placeholder">
    <i class="fas fa-user"></i>
</div>

<!-- With this -->
<img src="path/to/your/photo.jpg" alt="Your Name" class="profile-image">
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES6+)**: Interactive functionality
- **Font Awesome**: Icons
- **Google Fonts**: Typography (Inter font family)

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

## 🚀 Getting Started

1. **Download/Clone** the files to your local machine
2. **Customize** the content as described above
3. **Open** `index.html` in your web browser
4. **Deploy** to your preferred hosting service

## 🌐 Deployment Options

### GitHub Pages
1. Create a new repository
2. Upload your files
3. Go to Settings > Pages
4. Select source branch and save

### Netlify
1. Drag and drop your project folder
2. Get instant live URL
3. Connect to your Git repository for automatic updates

### Vercel
1. Import your Git repository
2. Deploy with one click
3. Get automatic deployments on push

## 📝 Customization Tips

### Adding New Sections
1. Add new `<section>` in HTML
2. Style it in CSS
3. Add smooth scrolling functionality in JavaScript

### Changing Animations
Modify the CSS animations in `styles.css`:
```css
@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}
```

### Adding More Projects
Duplicate the project card structure and update content:
```html
<div class="project-card">
    <!-- Your project content -->
</div>
```

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Internet Explorer 11+

## 📞 Support

If you need help customizing your portfolio:

1. Check the code comments for guidance
2. Review the CSS classes and structure
3. Test changes in your browser's developer tools
4. Ensure all file paths are correct

## 📄 License

This portfolio template is free to use for personal and commercial projects.

## 🙏 Credits

- **Font Awesome** for icons
- **Google Fonts** for typography
- **CSS Grid & Flexbox** for layouts
- **Modern CSS features** for animations

---

**Happy coding! 🎉**

Your portfolio is now ready to showcase your skills and projects to the world!
