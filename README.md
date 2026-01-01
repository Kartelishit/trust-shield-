# Trust Shield Website

A professional, modern, responsive website for Trust Shield - an AI-powered trust and safety platform designed to help users understand what they are seeing, hearing, and reading online.

## Features

- **8 Complete Pages**: Home, How It Works, Features, Trust Classification, Use Cases, Dashboard, About & Ethics, and Contact
- **Modern Design**: Clean, trustworthy design with soft gradients and calm colors
- **Fully Responsive**: Mobile-first design that works on all devices
- **SEO-Friendly**: Proper meta tags and semantic HTML structure
- **Accessible**: Well-structured, accessible typography and navigation

## Technology Stack

- **React 18** - Modern React with hooks
- **React Router** - Client-side routing
- **Vite** - Fast build tool and dev server
- **CSS3** - Custom CSS with CSS variables for theming

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:3000`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
/
├── index.html          # Main HTML file
├── package.json        # Dependencies and scripts
├── vite.config.js      # Vite configuration
├── src/
│   ├── main.jsx       # React entry point
│   ├── App.jsx        # Main app component with routing
│   ├── index.css      # Global styles
│   ├── components/    # Reusable components
│   │   ├── Navbar.jsx
│   │   ├── Navbar.css
│   │   ├── Footer.jsx
│   │   └── Footer.css
│   └── pages/         # Page components
│       ├── Home.jsx
│       ├── HowItWorks.jsx
│       ├── Features.jsx
│       ├── TrustClassification.jsx
│       ├── UseCases.jsx
│       ├── Dashboard.jsx
│       ├── About.jsx
│       └── Contact.jsx
```

## Pages Overview

1. **Home** - Hero section, key differentiators, and preview sections
2. **How It Works** - Step-by-step process explanation with example outputs
3. **Features** - Detailed feature descriptions (Image/Video, Voice, Scam Detection, Explainable Trust)
4. **Trust Classification** - Explanation of the three classification labels
5. **Use Cases** - Cards for different user groups (Students, Creators, Schools, General Public)
6. **Dashboard** - Content moderation dashboard overview
7. **About & Ethics** - Mission, values, and ethical framework
8. **Contact** - Contact form and information

## Design Philosophy

Trust Shield's website emphasizes:
- **Clarity over fear** - No fear-mongering or false panic
- **Responsible AI** - Distinguishing between creative AI content and deception
- **Transparency** - Clear explanations for all classifications
- **Trust** - Restoring trust through clarity, not control

## Customization

### Colors

Edit CSS variables in `src/index.css`:

```css
:root {
  --primary-blue: #2563eb;
  --secondary-purple: #7c3aed;
  /* ... other colors */
}
```

### Content

All content is in the page components in `src/pages/`. Edit the JSX files to update text, images, or structure.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is created for Trust Shield platform.

## Contact

For questions or feedback, visit the Contact page or reach out through the provided contact methods.

# trust-shield-
# trust-shield-
