# Anzo Portfolio

A bold, animated dark-mode portfolio built with React, Vite, Tailwind CSS, GSAP, and Remix Icon. The project recreates a high-impact studio-style landing experience with immersive sections, scroll animations, custom typography, video backgrounds, and polished visual details.

## Preview

Run the project locally and open:

```bash
http://127.0.0.1:5173/
```

## Features

- Interactive hero section with mouse-based tilt animation
- Smooth GSAP scroll-triggered text animations
- Full-screen portfolio sections with video and image assets
- Custom local fonts for a distinctive visual identity
- Responsive utility styling with Tailwind CSS
- Remix Icon integration for UI icons
- Production-ready Vite build setup

## Tech Stack

- React 18
- Vite 5
- Tailwind CSS
- GSAP
- Remix Icon
- ESLint

## Getting Started

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

Run lint checks:

```bash
npm run lint
```

## Project Structure

```text
Anzo-portfolio/
+-- public/
+-- src/
|   +-- assets/
|   |   +-- fonts
|   |   +-- images
|   |   +-- videos
|   +-- Components/
|   |   +-- Header.jsx
|   |   +-- Page1Bottom.jsx
|   |   +-- TiltText.jsx
|   +-- pages/
|   |   +-- Page1.jsx
|   |   +-- Page2.jsx
|   |   +-- Page3.jsx
|   |   +-- Page4.jsx
|   |   +-- Page5.jsx
|   |   +-- Page6.jsx
|   |   +-- Page7.jsx
|   +-- App.jsx
|   +-- index.css
|   +-- main.jsx
+-- index.html
+-- package.json
+-- tailwind.config.js
+-- vite.config.js
```

## Notes

- Local media assets are imported through Vite so they are bundled correctly during production builds.
- GSAP powers the tilt and scroll animations.
- Custom fonts are declared in `src/index.css`.

## Author

Created as a modern animated portfolio project inspired by premium studio-style web design.
