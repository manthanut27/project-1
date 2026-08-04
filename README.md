# Kessho Coffee — Specialty Roasters

> **Kessho Coffee** — A high-end static editorial webpage designed for a fictional specialty coffee roastery. Built as **DecodeLabs Frontend Internship Project 1**.

[![Live Demo Placeholder](https://img.shields.io/badge/Live_Demo-Pending_Deployment-blue?style=for-the-badge)](#)

---

## 📸 Preview

![Kessho Coffee Homepage Screenshot](./screenshots/homepage.png)

---

## 🛠️ Tech Stack

* **HTML5**: Clean, W3C-valid, semantic structure without external templates or preprocessors.
* **CSS3**: Vanilla CSS using modern styling techniques (CSS Grid, Flexbox, custom properties, animations).
* **JavaScript**: **None** (Strict adherence to project constraints — 100% HTML + CSS only).
* **Frameworks/Dependencies**: **None** (Zero third-party CSS framework dependencies).

---

## ✨ Key Features & Demonstrations

* **Editorial Aesthetic & Design System**: Custom CSS variables (`:root`) defining a warm, high-contrast color palette (Espresso `#2c1810`, Terracotta `#9f4121`, Cream `#fef8f3`), curated typography hierarchy combining *Playfair Display* and *Work Sans*, and consistent spatial tokens.
* **Semantic HTML Architecture**: Built with single `<h1>`, logical `<h2>`/`<h3>` heading hierarchy, landmarks (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`), explicit image `alt` descriptions, and accessible skip navigation links.
* **CSS-Only Interactivity & Animations**:
  * Staggered CSS keyframe entrance animations on page load.
  * Micro-interactions including button shimmer sweeps, image zoom on card hover, and animated navigation underlines.
  * Modern scroll-driven reveal enhancement via `@supports (animation-timeline: view())`.
* **Full Accessibility & Standards**:
  * `@media (prefers-reduced-motion: reduce)` overrides disabling non-essential motion.
  * Robust keyboard focus indicators (`:focus-visible`).
  * Dedicated `@media print` styles ensuring clean static rendering.

---

## 🚀 Local Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/manthanut27/project-1.git
   cd project-1
   ```

2. **Open the webpage**:
   Simply double-click `index.html` or open it in any web browser.

---

## 📝 License

Practice portfolio project for DecodeLabs Frontend Internship. Not a real business.
