# Portfolio - Evan Quiatol

[![React](https://img.shields.io/badge/React-19.0-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6.0+-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![CSS3](https://img.shields.io/badge/CSS3-Style-1572B6?style=flat-square&logo=css3&logoColor=white)](https://www.w3.org/Style/CSS/)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Deployment-222222?style=flat-square&logo=github&logoColor=white)](https://pages.github.com/)

Welcome to my portfolio repository. This project is an interactive web application designed to showcase my journey, data/development skills, and technical projects through an original football-themed user interface.

**Live Demo:** [https://qevan91.github.io/portfolio](https://qevan91.github.io/portfolio)

---

## Project Overview

This modern single-page application (SPA) functions as an interactive digital resume. Its primary feature is the **PitchPanel**, an animated football field that acts as the navigation menu. Moving between sections triggers smooth ball and player animations.

The portfolio is split into two main panels: a content area on the left highlighting structured information and a dynamic graphical area on the right, providing an engaging experience for visitors and recruiters alike.

---

## Tech Stack

The application is built using modern front-end technologies:
* **Core Framework:** React 19 (utilizing functional components and modern React hooks)
* **Routing:** React Router DOM v7
* **Build Tool & Dev Server:** Vite
* **Styling & Animations:** Pure CSS (CSS Variables, Flexbox, CSS Grid, and custom SVG animations)
* **Deployment:** GitHub Pages

---

## Project Structure

     portfolio
     ┣  public/
     ┃ ┗  images/               (Static assets and project screenshots)
     ┣  src/
     ┃ ┣  components/           (Reusable UI elements)
     ┃ ┃ ┣  LeftPanel/          (Content sections for the left side view)
     ┃ ┃ ┣  Header.jsx          (Application navigation header)
     ┃ ┃ ┗  PitchPanel.jsx      (Interactive football field navigation component)
     ┃ ┣  content/
     ┃ ┃ ┗  projectsContent.jsx (Local database containing detailed project logs)
     ┃ ┣  pages/
     ┃ ┃ ┣  MainPortfolio.jsx   (Main view coordinating active sections)
     ┃ ┃ ┗  ProjectDetail.jsx   (Detailed match report view for individual projects)
     ┃ ┣  App.jsx               (Router configuration and application root)
     ┃ ┣  index.css             (Global styles and design tokens)
     ┃ ┗  main.jsx              (React DOM initialization entry point)
     ┣  index.html              (Main HTML template)
     ┣  vite.config.js          (Vite compiler setup)
     ┣  package.json            (Project scripts and npm packages)
     ┗  eslint.config.js        (Linter rules)

---

## Local Installation & Setup

Follow these instructions to set up and run the project locally on your machine:

1. Clone the repository and navigate into the project directory:
````PowerShell
git clone https://github.com/qevan91/portfolio.git
cd portfolio
````

2. Install the required dependencies:
````PowerShell
npm install
````

3. Start the local Vite development server:
````PowerShell
npm run dev
````

4. Open your browser and go to the local address displayed in your terminal (usually `http://localhost:5173`).

---

## Contact & Social Links

Feel free to reach out to review my work or discuss opportunities:

* **Email:** quiatol.evan@gmail.com
* **LinkedIn:** [Evan Quiatol](https://www.linkedin.com/in/evan-quiatol-06a25b348/)
* **GitHub:** [@qevan91](https://github.com/qevan91)