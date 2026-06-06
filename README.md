# 🛡️ TruthLens AI

**A premium fake/deepfake video detection platform — built with Angular 18+, TypeScript, SCSS, Angular Material, and Chart.js.**

> Detect fake videos with AI precision. Advanced deepfake detection powered by neural intelligence.

---

## ✨ Features

- 🎨 **Premium SaaS-grade UI** — Glassmorphism, gradient meshes, neural-network backgrounds
- ⚡ **Angular 18+ standalone components** with lazy-loaded routes
- 🌗 **Dark futuristic AI aesthetic** with Indigo/Violet/Cyan accent system
- 📊 **Live charts** (line, bar, pie, radar) via Chart.js + ng2-charts
- 📱 **Fully responsive** — mobile, tablet, desktop
- 🔐 **Auth flows** — split-screen Login & Register with password strength indicator
- 🧠 **Analyzer** — paste any video URL → loading animation → static deepfake report
- 📈 **Dashboard** — KPI widgets, recent analyses table, Fake-vs-Real distribution
- 🗂️ **History page** — filterable, paginated table of past analyses
- 📄 **Report Details** — full breakdown with radar chart and AI explanation

---

## 🏗️ Pages

| Route | Description |
|---|---|
| `/` | Landing page (Hero, Features, How-it-works, Demo, Stats, Testimonials, Pricing, FAQ, CTA, Footer) |
| `/login` | Split-screen login |
| `/register` | Registration with password strength meter |
| `/dashboard` | Authenticated dashboard with charts |
| `/analyze` | Video URL analyzer + simulated AI breakdown |
| `/history` | Paginated history of scans |
| `/reports/:id` | Detailed report page |

---

## 🚀 Getting Started

```bash
# 1. Install dependencies
npm install

# 2. Run dev server
npm start
# → opens http://localhost:4200

# 3. Production build
npm run build
```

> Requires **Node.js 18.19+ or 20.11+** and **Angular CLI 18+**.

---

## 🎨 Design System

```scss
--color-primary:   #6366F1   // Indigo
--color-secondary: #8B5CF6   // Violet
--color-accent:    #06B6D4   // Cyan
--color-dark:      #0F172A   // Slate-900
--color-light:     #F8FAFC   // Slate-50
```

Typography pairs **Space Grotesk** (display) with **Inter** (body) for a refined editorial feel.

---

## 📁 Project Structure

```
src/
├── app/
│   ├── core/                # Models, services, guards
│   ├── shared/              # Reusable components
│   ├── layouts/             # Public & Dashboard shells
│   ├── pages/               # Route-level components
│   ├── app.component.ts
│   ├── app.config.ts
│   └── app.routes.ts
├── styles/                  # Global SCSS
├── styles.scss
├── index.html
└── main.ts
```

---

## 📝 License

MIT — built as a portfolio / demo product. All data is **simulated**; no real video analysis is performed.
