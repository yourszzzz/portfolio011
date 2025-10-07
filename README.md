# Personal Portfolio Website 🚀

A modern, responsive, and visually stunning personal portfolio website designed to showcase your skills, projects, achievements, and professional journey. This portfolio goes beyond LinkedIn with beautiful animations, an intuitive user experience, and a professional design that stands out.

![Portfolio Preview](https://img.shields.io/badge/Status-Ready-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ Features

### 🎨 Modern Design
- **Dark Theme**: Eye-friendly dark color scheme with gradient accents
- **Smooth Animations**: Professional scroll animations, typing effects, and transitions
- **3D Effects**: Interactive project cards with 3D hover effects
- **Glassmorphism**: Modern UI elements with backdrop blur effects
- **Custom Cursor**: Interactive cursor follower for enhanced UX

### 📱 Fully Responsive
- Mobile-first design approach
- Perfect display on all devices (phones, tablets, desktops)
- Hamburger menu for mobile navigation
- Optimized images and performance

### 🔥 Key Sections

1. **Hero Section** - Professional introduction with animated typing effect
2. **Professional Summary** - Detailed about section with animated statistics
3. **Education** - Timeline-based academic journey
4. **Skills** - Categorized skills with animated progress bars
5. **Projects** - Showcase of your work with GitHub and demo links
6. **Hackathons & Competitions** - Your achievements and wins
7. **Certifications** - Professional credentials and courses
8. **Achievements & Extracurriculars** - Leadership and community involvement
9. **Contact Section** - Get in touch form and social links

## 🚀 Quick Start

### View Locally
1. Open `index.html` in your web browser
2. That's it! Your portfolio is ready to view

### With a Local Server (Recommended)
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Then open http://localhost:8000
```

## 🎨 Customization Guide

### 1. Update Personal Information in `index.html`

- **Name & Title**: Search for "Alex Johnson" and replace with your name
- **Description**: Update all personal descriptions and summaries
- **Social Links**: Replace GitHub, LinkedIn, email, and other social URLs
- **Profile Image**: Update the image URL in the hero section
- **Contact Info**: Update email, phone, and location

### 2. Update Projects

Replace the project cards with your actual projects:
- Project images (use 600x400px recommended)
- Project titles and descriptions
- GitHub repository links
- Live demo links
- Technology tags

### 3. Update Skills

Modify skill categories and proficiency levels:
- Edit skill names
- Adjust progress percentages (data-progress attribute)
- Add or remove skill categories

### 4. Update Education

Replace with your educational background:
- Degree and institution
- Dates and GPA
- Achievements and honors

### 5. Update Hackathons & Certifications

Add your own:
- Hackathon wins and participations
- Professional certifications
- Credential links

### 6. Customize Colors in `styles.css`

```css
:root {
    --primary-color: #6366f1;    /* Change to your brand color */
    --secondary-color: #ec4899;
    --accent-color: #14b8a6;
}
```

### 7. Update Typing Animation in `script.js`

```javascript
const roles = [
    'Your Role 1',
    'Your Role 2',
    'Your Role 3'
];
```

## 🌐 Deployment

### GitHub Pages (Free)
1. Create a GitHub repository
2. Upload all files
3. Go to Settings > Pages
4. Select main branch
5. Site live at: `https://yourusername.github.io/repository-name`

### Netlify (Free)
1. Drag and drop your folder at [Netlify](https://www.netlify.com/)
2. Instant deployment!

### Vercel (Free)
1. Install: `npm i -g vercel`
2. Run: `vercel`
3. Follow prompts

## 📸 Image Guidelines

- **Profile Picture**: 400x400px, square, JPG/PNG
- **Project Images**: 600x400px, JPG/PNG/WebP
- Optimize images before uploading (use TinyPNG)

## 🔧 Contact Form Setup

The form currently shows an alert. To make it functional:

**Option 1: FormSpree**
```html
<form action="https://formspree.io/f/your-form-id" method="POST">
```

**Option 2: Netlify Forms**
```html
<form name="contact" method="POST" data-netlify="true">
```

## 📊 Add Analytics (Optional)

Add Google Analytics before `</head>`:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
```

## 💡 Tips

1. Replace ALL sample data with your actual information
2. Use high-quality images
3. Keep content concise and impactful
4. Test on multiple devices
5. Update regularly with new projects

## 🐛 Troubleshooting

- **Animations not working**: Check browser console, clear cache
- **Images not loading**: Verify URLs are correct and publicly accessible
- **Mobile menu issues**: Ensure JavaScript file is properly linked

## 📄 License

Open source and available under the MIT License.

## 🌟 Support

Need help? Check:
- Code comments in files
- [MDN Web Docs](https://developer.mozilla.org/)
- [Stack Overflow](https://stackoverflow.com/)

---

**Made with ❤️ and ☕**

Happy Coding! 🚀