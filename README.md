# Interactive Project Showcase Slider

A sophisticated, full-screen interactive slider/carousel built with Next.js and GSAP animations. This application showcases creative projects with advanced 3D animations, text splitting effects, and smooth transitions.

## 🎯 Features

### Core Functionality
- **Full-screen interactive slider** with smooth transitions
- **Mouse wheel navigation** (scroll up/down to change slides)
- **Touch gesture support** for mobile devices
- **Advanced GSAP animations** with 3D transformations
- **Text splitting effects** using GSAP SplitText plugin
- **Responsive design** optimized for desktop and mobile

### Animation Features
- 3D slide transitions with scale, rotation, and translation
- Staggered text animations with word and line splitting
- Dynamic clip-path reveals for slide transitions
- Smooth easing with power4.inOut and power4.out
- Performance optimized with `will-change` and `force3D`

### Content Management
- Easy slide configuration via `slides.js`
- Project images, titles, descriptions, and tags
- Navigation links to project pages
- Slide counter (current/total slides)

## 🛠️ Technology Stack

- **Framework**: Next.js 15.4.2
- **React**: 19.1.0
- **Animation**: GSAP 3.13.0 + SplitText plugin
- **Styling**: CSS with custom animations
- **Fonts**: DM Sans & DM Mono (Google Fonts)

## 📦 Dependencies

### Core Dependencies
```json
{
  "@gsap/react": "^2.1.2",
  "gsap": "^3.13.0",
  "next": "15.4.2",
  "react": "19.1.0",
  "react-dom": "19.1.0"
}
```

### Development Dependencies
- Node.js 18+ (recommended)
- npm, yarn, pnpm, or bun package manager

## 🚀 Getting Started

### Prerequisites
- Node.js 18.0.0 or higher
- npm, yarn, pnpm, or bun

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd component-10
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   # or
   bun install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to view the application.

## 📁 Project Structure

```
component-10/
├── public/                    # Static assets
│   ├── slide-img-1.jpg       # Project images
│   ├── slide-img-2.jpg
│   ├── slide-img-3.jpg
│   ├── slide-img-4.jpg
│   └── *.svg                 # Icons and graphics
├── src/
│   ├── app/                  # Next.js App Router
│   │   ├── globals.css       # Global styles
│   │   ├── layout.js         # Root layout
│   │   └── page.js           # Main page component
│   └── components/
│       └── Slider/
│           ├── Slider.jsx    # Main slider component
│           └── slides.js     # Slide data configuration
├── package.json              # Dependencies and scripts
├── next.config.mjs           # Next.js configuration
└── jsconfig.json             # JavaScript configuration
```

## ⚙️ Configuration

### Adding New Slides
Edit `src/components/Slider/slides.js` to add or modify slides:

```javascript
const slides = [
  {
    slideTitle: "Your Project Title",
    slideDescription: "Project description here...",
    slideUrl: "/projects/your-project",
    slideTags: ["Tag1", "Tag2", "Tag3"],
    slideImg: "/your-image.jpg",
  },
  // ... more slides
];
```

### Customizing Animations
The slider uses GSAP for animations. Key animation settings are in `src/components/Slider/Slider.jsx`:

- **Transition duration**: 2 seconds for exit, 1.5 seconds for entry
- **Easing**: power4.inOut for exit, power4.out for entry
- **3D effects**: scale, rotation, and translation
- **Text animation**: Staggered with 0.1 second delays

### Styling
Global styles are in `src/app/globals.css`. Key styling features:

- Dark theme with black background
- White text with uppercase transformation
- Responsive typography (5rem on desktop, 2rem on mobile)
- Full-screen layout with viewport units

## 🚀 Deployment

### Vercel (Recommended)
1. **Connect your repository** to Vercel
2. **Deploy automatically** on push to main branch
3. **Environment variables** (if needed) can be set in Vercel dashboard

### Manual Deployment
1. **Build the application**
   ```bash
   npm run build
   ```

2. **Start production server**
   ```bash
   npm start
   ```

### Other Platforms
The application can be deployed to any platform that supports Node.js:

- **Netlify**: Use `npm run build` and set build command
- **Railway**: Connect repository and deploy
- **DigitalOcean App Platform**: Deploy with Node.js preset
- **AWS Amplify**: Connect repository and build

## 🔧 Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

## 📱 Browser Support

- **Modern browsers**: Chrome, Firefox, Safari, Edge
- **Mobile**: iOS Safari, Chrome Mobile
- **Features**: ES6+, CSS Grid, CSS Custom Properties

## 🎨 Customization

### Changing Colors
Edit `src/app/globals.css`:
```css
body {
  background-color: #your-color; /* Change background */
}

h1, p, a {
  color: #your-text-color; /* Change text color */
}
```

### Modifying Animations
Edit `src/components/Slider/Slider.jsx`:
```javascript
// Change transition duration
duration: 2, // Exit animation
duration: 1.5, // Entry animation

// Change easing
ease: "power4.inOut", // Exit easing
ease: "power4.out", // Entry easing
```

### Adding New Features
- **Keyboard navigation**: Add event listeners for arrow keys
- **Auto-play**: Implement timer-based slide changes
- **Progress indicators**: Add dots or progress bar
- **Custom transitions**: Modify GSAP animations

## 🐛 Troubleshooting

### Common Issues

1. **GSAP SplitText not working**
   - Ensure GSAP is properly imported
   - Check if SplitText plugin is registered

2. **Animations not smooth**
   - Verify `will-change` CSS properties are set
   - Check browser supports 3D transforms

3. **Mobile touch not working**
   - Ensure touch events are properly handled
   - Check for conflicting touch handlers

4. **Build errors**
   - Clear `.next` folder and node_modules
   - Reinstall dependencies

### Performance Optimization
- Images are optimized with `object-fit: cover`
- Animations use `force3D: true` for hardware acceleration
- DOM elements are created/destroyed for memory efficiency

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Create an issue in the repository
- Check the troubleshooting section above
- Review GSAP documentation for animation questions

---

**Built with ❤️ using Next.js and GSAP**
