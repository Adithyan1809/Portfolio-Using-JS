<div align="center">

# 🌐 Portfolio Using JS

### *React 18 & Parcel Single-Page Portfolio Site*

[![React](https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Parcel](https://img.shields.io/badge/Parcel-2.7-21374B?style=for-the-badge)](https://parceljs.org/)
[![GitHub Pages](https://img.shields.io/badge/Deploy-gh--pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)](https://pages.github.com/)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue?style=for-the-badge)](LICENSE)

*An earlier React + Parcel personal portfolio website customized from the GitHub Codespaces JS Portfolio Template — superseded by [**Adithyan1809/Portfolio**](https://github.com/Adithyan1809/Portfolio) ([adithyanp.me](https://adithyanp.me)).*

</div>

---

## ✨ Sections & Features

- **Fixed Top Navigation (`Header.jsx`):** Smooth anchor links to `#home`, `#about`, `#portfolio`, and `#footer`.
- **Hero Section (`Home.jsx`):** Displays name, *AIML Student* title, background imagery, and scroll cue.
- **About & Core Focus (`About.jsx`):** Highlights core focus areas — *Machine Learning*, *Deep Learning*, *Data Analysis*, *Data Visualization*, *Data Mining*, and *Data Structures*.
- **Project Showcase (`Portfolio.jsx`):** Responsive card grid paired with workspace imagery.
- **Social Footer (`Footer.jsx`):** Links to GitHub, LinkedIn, Instagram, and email (`siteProps` in `src/App.jsx`).
- **Dev Container & GitHub Pages Support:** Includes `.devcontainer/` configuration and `gh-pages` deployment scripts.

---

## 📁 Project Structure

```text
Portfolio-Using-JS/
├── .devcontainer/
│   └── devcontainer.json       # GitHub Codespaces configuration
├── src/
│   ├── Components/
│   │   ├── About.jsx           # Skills & bio section
│   │   ├── Footer.jsx          # Configurable social icon footer
│   │   ├── Header.jsx          # Fixed top navigation bar
│   │   ├── Home.jsx            # Hero section
│   │   └── Portfolio.jsx       # Project cards grid
│   ├── images/                 # Background photos & SVG social icons
│   ├── App.jsx                 # Root component & siteProps configuration
│   ├── index.html              # HTML entry point
│   ├── index.js                # React 18 root mount
│   └── styles.css              # Global layout & typography styles
├── package.json                # Parcel & gh-pages scripts
└── LICENSE
```

---

## 🚀 Getting Started

### 1. Clone & Install

```bash
git clone https://github.com/Adithyan1809/Portfolio-Using-JS.git
cd Portfolio-Using-JS
npm install
```

### 2. Run Locally

```bash
npm start
```

### 3. Build & Deploy to GitHub Pages

```bash
# Standard Parcel production build
npm run build

# Build & deploy to gh-pages branch
npm run deploy
```

---

> Looking for my current flagship portfolio? Visit **[adithyanp.me](https://adithyanp.me)** or see **[Adithyan1809/Portfolio](https://github.com/Adithyan1809/Portfolio)**.
