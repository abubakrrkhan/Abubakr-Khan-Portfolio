# ⚡ Abubakr Khan — AI & ML Engineer Portfolio

<div align="center">

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=white)](https://greensock.com/gsap/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

<br>

**A cinematic, high-performance, cyberpunk & retro-futuristic personal portfolio website built with Vanilla HTML5, CSS3, JavaScript, and GSAP animations.**

[Explore Live Demo](https://abubakrrkhan.github.io/Abubakr-Khan-Portfolio/site/) • [Report Bug](https://github.com/abubakrrkhan/Abubakr-Khan-Portfolio/issues) • [Request Feature](https://github.com/abubakrrkhan/Abubakr-Khan-Portfolio/issues)

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Design Aesthetics & UI/UX](#-design-aesthetics--uiux)
- [Featured Projects](#-featured-projects)
- [Skill Matrix & Tech Stack](#-skill-matrix--tech-stack)
- [Project Directory Structure](#-project-directory-structure)
- [Getting Started](#-getting-started)
- [Customization Guide](#-customization-guide)
- [Author & Contact](#-author--contact)
- [License](#-license)

---

## 🌟 Overview

This repository houses the personal portfolio of **Abubakr Khan**, an AI Engineering specialist focused on Computer Vision, Deep Learning, and Autonomous AI Agent systems.

Designed with an immersive editorial and sci-fi aesthetic, the portfolio showcases interactive character art, dynamic HUD matrices, an interactive 3D certificate gallery, and smooth scroll-triggered transitions powered by GSAP.

---

## ✨ Key Features

- **🎬 Cinematic Hero Stage**: Layered 3D typography, focal character silhouettes, and animated backdrop geometry.
- **⚡ Cyberpunk HUD Skill Matrix**: Real-time telemetry vibe featuring language proficiency tracks, computing competencies, and data science skill nodes.
- **🖼️ 3D Archive Gallery**: Interactive certificate vault with dynamic depth rotation and zoom overlays.
- **🎯 Interactive Project Showcase**: Custom hover cursor ("VIEW") tracking, rich project previews, and direct repository links.
- **🌐 Radial Contact Finale**: Fluid social hubs connecting WhatsApp, GitHub, LinkedIn, and Email with character cutout alignment.
- **✨ Custom SVG Grain Overlay**: Procedurally generated fractal noise overlay for a filmic, high-end texture.
- **📱 Fully Responsive**: Tailored fluid layouts adapting seamlessly from mobile devices up to ultra-wide 4K monitors.

---

## 🎨 Design Aesthetics & UI/UX

| Element | Specification |
| :--- | :--- |
| **Typography** | `Anton`, `Oswald`, and `Space Grotesk` (Google Fonts) |
| **Color Palette** | Deep Void (`#0d0e12`), Crimson Energy (`#e63946`), Cyber Cyan (`#00f0ff`), Clean White (`#f5f5f7`) |
| **Motion & Scroll** | GSAP 3.12 + ScrollTrigger for scroll-driven animations & magnetic cursor tracking |
| **Visual Effects** | Glassmorphism, CSS Blend Modes, Fractal Noise Grain, Radial Backlights, Scanlines |

---

## 🚀 Featured Projects

| Project | Description | Stack | Link |
| :--- | :--- | :--- | :---: |
| **Driver Drowsiness Detection** | Real-time driver safety monitoring system using Eye Aspect Ratio (EAR) algorithms. | `Python` `OpenCV` `Dlib` `PyQt5` | [View Repo](https://github.com/abubakrrkhan/driver-drowsiness-detection) |
| **Face Recognition System** | High-precision facial verification pipeline delivering 94%+ accuracy using deep FaceNet embeddings. | `TensorFlow` `OpenCV` `FaceNet` | [View Repo](https://github.com/abubakrrkhan/face-recognition-system) |
| **Object Detection System** | High-speed multi-class real-time object tracking and identification server. | `YOLOv8` `OpenCV` `Flask` | [View Repo](https://github.com/abubakrrkhan/object-detection-system) |
| **AI Research Agent** | Autonomous multi-step web scraping and intelligent research compilation agent. | `LangChain` `OpenAI API` `Flask` | [View Repo](https://github.com/abubakrrkhan/ai-research-agent) |

---

## 🛠️ Skill Matrix & Tech Stack

### Core Competencies
- **Artificial Intelligence & ML**: TensorFlow, PyTorch, Scikit-learn, YOLOv8, FaceNet
- **Agentic AI & LLMs**: LangChain, HuggingFace Transformers, OpenAI API
- **Computer Vision**: OpenCV, Dlib, MediaPipe, Image Segmentation
- **Backend & APIs**: Python, Flask, FastAPI, RESTful APIs
- **Languages**: Python, C++, C, Java, JavaScript, SQL
- **Data Engineering**: Pandas, NumPy, Matplotlib, Data Preprocessing

---

## 📁 Project Directory Structure

```text
Abubakr-Khan-Portfolio/
├── README.md               # Comprehensive project documentation
└── site/                   # Web application source files
    ├── favicon.svg         # Monogram SVG vector favicon
    ├── index.html          # Semantic HTML5 single-page application
    ├── styles.css          # Design system, HUD panels, and layout rules
    ├── script.js           # GSAP animations, 3D gallery, cursor & counters
    └── images/             # Visual character assets, backdrops, and decor
        ├── abubakr 1.png
        ├── abubakr 2.png
        ├── abubakr 4.png
        ├── abubakr cutout.png
        ├── abubakr gallery.png
        ├── abubakr-about.png
        ├── abubakr-cutout.png
        ├── abubakr-final-pose.png
        └── decor.png
```

---

## 💻 Getting Started

### Prerequisites
- Any modern web browser (Google Chrome, Firefox, Safari, Edge, Brave).
- No build tools or Node.js runtime required (runs on pure native web technologies).

### Local Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/abubakrrkhan/Abubakr-Khan-Portfolio.git
   cd Abubakr-Khan-Portfolio
   ```

2. **Run locally:**
   - **Option A (VS Code Live Server)**: Right-click `site/index.html` and select **"Open with Live Server"**.
   - **Option B (Python HTTP Server)**:
     ```bash
     python -m http.server 8000
     ```
     Navigate to `http://localhost:8000/site/` in your browser.
   - **Option C (Direct File Open)**: Open `site/index.html` directly in your browser.

---

## ⚙️ Customization Guide

- **Personal Information**: Edit name, bio, experience, and education directly in `site/index.html`.
- **Certificates**: Add or update your certificate images in `site/index.html` inside the `#cert-gallery` container.
- **Projects**: Update cards, links, and tags inside the `#projects` and `#contact` sections.
- **Styling**: Modify theme colors, HUD glows, and font settings in `site/styles.css` using CSS custom properties.

---

## 👤 Author & Contact

**Abubakr Khan**
*AI & Machine Learning Engineer*

- 🌐 **GitHub**: [@abubakrrkhan](https://github.com/abubakrrkhan)
- 💼 **LinkedIn**: [Abubakr Khan](https://linkedin.com/in/abubakr-khan-820601300)
- ✉️ **Email**: [kabubakr480@gmail.com](mailto:kabubakr480@gmail.com)
- 💬 **WhatsApp**: [+92 333 5248579](https://wa.me/923335248579)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

<div align="center">
  <sub>Crafted with ⚡ and precision by Abubakr Khan. © 2026 All rights reserved.</sub>
</div>
