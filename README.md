# Emmanuel Abel - Portfolio Website

A modern, responsive personal portfolio website featuring a premium dark theme with stunning visual effects and smooth animations for practice.

## 🌟 Features

- **Modern Dark Theme**: Premium dark design with gradient accents and glassmorphism effects
- **Responsive Design**: Fully responsive across all devices (mobile, tablet, desktop)
- **Interactive Animations**: Smooth transitions, hover effects, and animated gradients
- **Three-Page Layout**:
  - Home: Profile card with bio, avatar, social links, and interests
  - About: Detailed journey, goals, and personal reflections
  - Contact: Functional contact form with validation
- **Dynamic Avatar Upload**: Upload and preview profile photos in real-time
- **Form Validation**: Client-side validation with helpful error messages
- **Accessible**: ARIA labels and semantic HTML for better accessibility
- **Performance Optimized**: Lightweight with smooth 60fps animations

## 🚀 Live Demo
https://tjprofilecard2.netlify.app/


## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Custom properties, Grid, Flexbox, animations
- **JavaScript (Vanilla)**: Form validation, dynamic interactions
- **Design**: Custom gradient themes, glassmorphism, backdrop filters

## 📋 Project Structure

```
portfolio-website/
│
├── index.html              # Home page
├── about.html              # About page
├── contact.html            # Contact page
│
├── styles.css              # Main stylesheet
├── navigation.css          # Navigation styles
├── about.css               # About page styles
├── contact.css             # Contact page styles
│
├── script.js               # Main JavaScript (avatar upload, time display)
├── nav.js                  # Navigation functionality
├── contact.js              # Contact form validation
│
└── TJ1.png                 # Profile avatar
```

## 🎨 Design Features

### Color Palette
- Primary Purple: `#8b5cf6`
- Secondary Blue: `#3b82f6`
- Success Green: `#10b981`
- Error Red: `#ef4444`
- Warning Orange: `#f59e0b`
- Background: `#0a0a0a` with gradient overlays

### Key Design Elements
- Glassmorphism cards with backdrop blur
- Animated gradient borders on hover
- Floating particles background effect
- Smooth cubic-bezier transitions
- Pulsing gradient orbs
- Interactive hover states

## 💻 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Basic text editor (VS Code recommended)
- Optional: Live server extension for development

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/TJ-Abel/HNGTASK1.git
cd portfolio-website
```

2. **Open with Live Server**
   - If using VS Code, right-click `index.html` and select "Open with Live Server"
   - Or simply open `index.html` in your browser

3. **Customize Content**
   - Update personal information in HTML files
   - Replace `TJ1.png` with your own avatar
   - Modify colors in CSS files if desired

## 🔧 Customization Guide

### Changing Colors
Edit the gradient values in CSS files:
```css
/* In styles.css, navigation.css, etc. */
background: linear-gradient(135deg, #YOUR_COLOR_1 0%, #YOUR_COLOR_2 100%);
```

### Updating Personal Info
1. Edit `index.html` for home page content
2. Edit `about.html` for biography and goals
3. Edit `contact.html` for contact information
4. Update social media links in all files

### Adding New Pages
1. Create new HTML file
2. Copy navigation structure from existing pages
3. Link in navigation menu
4. Create corresponding CSS file if needed

## 📱 Responsive Breakpoints

- **Mobile**: < 480px
- **Tablet**: 480px - 768px
- **Desktop**: > 768px
- **Large Desktop**: > 900px

## ✨ Features Breakdown

### Home Page
- Dynamic profile card with avatar
- Real-time millisecond display
- Avatar upload functionality
- Social media integration
- Hobbies and dislikes sections

### About Page
- Personal journey narrative
- Career goals and aspirations
- Areas of growth
- Letter to future self
- Additional reflections

### Contact Page
- Form validation (name, email, subject, message)
- Real-time error feedback
- Success message display
- Alternative contact methods
- Social media links

## 🧪 Testing

The website includes test IDs for automated testing:
- `test-profile-card`
- `test-user-name`
- `test-user-avatar`
- `test-contact-form`
- And many more...

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Emmanuel Abel**
- Twitter: [@EmTAbel](https://x.com/EmTAbel)
- LinkedIn: [emmanuel-tjabel](https://linkedin.com/in/emmanuel-tjabel)
- GitHub: [@TJ-Abel](https://github.com/TJ-Abel)

## 🙏 Acknowledgments

- Design inspiration from modern UI/UX trends
- Gradient color schemes from various design resources
- Icons: Unicode emoji characters
- Font: Inter, Segoe UI (system fonts)

## 📈 Future Enhancements

- [ ] Add blog section
- [ ] Implement dark/light mode toggle
- [ ] Add project portfolio showcase
- [ ] Integrate backend for contact form
- [ ] Add animations library (Framer Motion)
- [ ] Implement lazy loading for images
- [ ] Add SEO optimization
- [ ] Create custom cursor effect
- [ ] Add scroll animations

## 🐛 Known Issues

- None at the moment. Report issues in the Issues tab!

---

**⭐ Star this repo if you found it helpful!**

Made with ❤️ by Emmanuel Abel