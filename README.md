# Professional Portfolio Website

A modern, responsive portfolio website for a Marketing and Customer Service Professional specializing in call center operations.

## Features

- **Hero Section**: Eye-catching introduction with professional statistics
- **About Section**: Comprehensive professional background and value proposition
- **Experience Timeline**: Detailed work history with key achievements
- **Skills Section**: Visual representation of core competencies
- **Gallery**: Space for professional photos including King's Doner work experience
- **Contact Form**: Easy-to-use contact section for potential employers
- **Fully Responsive**: Optimized for all devices (desktop, tablet, mobile)
- **Modern Design**: Clean, professional aesthetic with smooth animations

## Customization Guide

### Adding Your Photos

The website has placeholder images that need to be replaced with your actual professional photos:

1. **Hero Section Photo** (`src/components/Hero.tsx`):
   - Replace the SVG placeholder with your professional headshot
   - Recommended: High-quality portrait photo (500x500px or larger)

2. **Gallery Section** (`src/components/Gallery.tsx`):
   - **Featured Image**: Your photo receiving customer orders at King's Doner
   - **Professional Headshot**: Your formal professional photo
   - **Additional Photo**: Another professional work photo
   - Replace the placeholder SVG elements with actual image URLs or import statements

### Updating Contact Information

Edit the following files to add your actual contact details:

- `src/components/Contact.tsx`: Email and phone number in the info cards
- `src/components/Footer.tsx`: Email and phone number in the footer section

### Customizing Content

- **Professional Summary**: Edit `src/components/Hero.tsx` to update your introduction
- **About Text**: Modify `src/components/About.tsx` to reflect your unique background
- **Experience**: Update `src/components/Experience.tsx` with your actual work history
- **Skills**: Adjust skill levels and categories in `src/components/Skills.tsx`

## Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

## Technology Stack

- React 18 with TypeScript
- Vite for fast development and optimized builds
- CSS Modules for component styling
- Responsive design with mobile-first approach

## Deployment

The built files in the `dist` folder can be deployed to any static hosting service:
- Netlify
- Vercel
- GitHub Pages
- AWS S3
- Any web server

## License

This portfolio is for professional use by the owner.
