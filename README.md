# Personal Portfolio Website

A modern, responsive personal portfolio website built with HTML5, CSS3, and JavaScript. This project showcases a clean design with smooth animations, interactive features, and a fully responsive layout that works seamlessly across all devices.

## 🌟 Features

### Design & Layout
- **Responsive Design**: Fully responsive layout that adapts to all screen sizes (desktop, tablet, mobile)
- **Modern UI/UX**: Clean and professional design with smooth transitions and animations
- **Smooth Scrolling**: Seamless navigation between sections with smooth scroll behavior
- **Gradient Backgrounds**: Eye-catching gradient hero section
- **Custom Cursor**: Interactive custom cursor with follower effect (desktop only)

### Sections
1. **Hero Section**
   - Animated introduction with typing effect
   - Call-to-action buttons
   - Social media links
   - Gradient background

2. **About Section**
   - Profile image placeholder
   - Personal information
   - Contact details
   - Downloadable CV button

3. **Skills Section**
   - Visual skill cards with icons
   - Animated progress bars
   - Percentage indicators
   - Counter animation on scroll

4. **Projects Section**
   - Grid layout of project cards
   - Image overlays with links
   - Technology tags
   - Hover effects

5. **Contact Section**
   - Contact information display
   - Functional contact form
   - Form validation
   - Social media integration

6. **Footer**
   - Quick navigation links
   - Social media links
   - Copyright information

### Interactive Features
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Active Navigation**: Automatically highlights the current section in navigation
- **Scroll-to-Top Button**: Appears after scrolling down
- **Animated Skill Bars**: Progress bars animate on scroll
- **Skill Counter**: Percentage counters animate from 0 to target value
- **Form Handling**: Contact form with basic validation
- **Project Filtering**: Clickable tags for future filtering functionality
- **Hover Effects**: Interactive hover states on all clickable elements
- **Hide Navbar on Scroll**: Navbar hides when scrolling down, appears when scrolling up

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and modern HTML features
- **CSS3**: 
  - Flexbox and Grid layouts
  - CSS Variables for theming
  - Keyframe animations
  - Media queries for responsiveness
  - Gradients and shadows
- **JavaScript (Vanilla)**:
  - DOM manipulation
  - Event listeners
  - Intersection Observer API
  - Smooth scrolling
  - Animation triggers

## 📁 Project Structure

```
portfolio-website/
├── index.html              # Main HTML file
├── css/
│   └── styles.css         # All CSS styles and animations
├── js/
│   └── script.js          # All JavaScript functionality
├── assets/
│   └── images/            # Image assets (placeholder)
├── .gitignore             # Git ignore file
└── README.md              # Project documentation
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A code editor (VS Code, Sublime Text, etc.) - optional

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   ```

2. **Navigate to project directory**
   ```bash
   cd portfolio-website
   ```

3. **Open in browser**
   - Simply open `index.html` in your web browser
   - Or use a local server (Live Server extension in VS Code recommended)

### Using Live Server (Recommended)
1. Install Live Server extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## 🎨 Customization Guide

### Changing Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --text-color: #333;
    /* Add more custom colors */
}
```

### Updating Content

#### Personal Information
1. Open `index.html`
2. Update text in:
   - Hero section (name, title, description)
   - About section (bio, contact info)
   - Skills section (add/remove skills)
   - Projects section (project details)
   - Footer section

#### Adding Images
1. Place images in `assets/images/` folder
2. Update image sources in `index.html`:
   ```html
   <img src="assets/images/your-photo.jpg" alt="Your Name">
   ```

#### Adding Projects
1. Copy a project card in the projects section
2. Update:
   - Image source
   - Project title and description
   - Technology tags
   - Links (live demo, GitHub)

### Modifying Animations
Edit animation settings in `styles.css`:
```css
@keyframes yourAnimation {
    /* Your keyframes */
}
```

## 📱 Responsive Breakpoints

- **Desktop**: > 768px
- **Tablet**: 481px - 768px
- **Mobile**: < 480px

## 🌐 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)

## ⚡ Performance Optimization

- Minified CSS and JavaScript (production)
- Optimized images
- Lazy loading for images
- Efficient animations using CSS transforms
- Minimal external dependencies

## 📋 Features Checklist

- [x] Responsive navigation bar
- [x] Mobile hamburger menu
- [x] Hero section with animations
- [x] About section
- [x] Skills section with progress bars
- [x] Animated skill counters
- [x] Projects gallery
- [x] Contact form
- [x] Footer with social links
- [x] Scroll-to-top button
- [x] Smooth scrolling
- [x] Active navigation highlighting
- [x] Custom cursor (desktop)
- [x] Intersection Observer animations
- [x] Form validation

## 🔧 Future Enhancements

- [ ] Add dark mode toggle
- [ ] Implement project filtering by technology
- [ ] Add blog section
- [ ] Integrate backend for contact form
- [ ] Add testimonials section
- [ ] Implement multilingual support
- [ ] Add loading animation
- [ ] Create custom 404 page
- [ ] Add meta tags for SEO
- [ ] Integrate Google Analytics
- [ ] Add PWA functionality
- [ ] Implement lazy loading for images

## 📝 Best Practices Implemented

- Semantic HTML5 elements
- BEM-like CSS naming convention
- Mobile-first responsive design
- Accessibility considerations (ARIA labels)
- Clean and commented code
- Version control with Git
- Cross-browser compatibility
- Performance optimized

## 🐛 Known Issues

None at the moment. Please report any issues you find!

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Chitransh Singh**
- GitHub: [@chitranshsingh]
- LinkedIn: [Chitransh Singh]
- Email: chitransh.singh@example.com
- Phone: +91 98765 43210

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- Inspiration from various portfolio designs
- Community feedback and suggestions

## 📞 Support

For support, email chitransh.singh@example.com or open an issue in the repository.

## 🔄 Version History

* **v1.0.0** (Current)
  * Initial release
  * Complete portfolio with all sections
  * Fully responsive design
  * Interactive features and animations

---

**Note**: Remember to replace placeholder content (name, email, social links, images) with your actual information before deploying!

Made with ❤️ and JavaScript
