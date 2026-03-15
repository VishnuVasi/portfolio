# 🚀 Vasanth M — Personal Portfolio Website

A dark-themed, interactive developer portfolio built with vanilla HTML, CSS, and JavaScript. Features a live particle network background, smooth scroll-reveal animations, and direct links to all data projects.

🔗 **Live Site:** [vasanth-portfolio.vercel.app](https://vasanth-portfolio.vercel.app)

---

## 📸 Preview

> Dark space-tech aesthetic · Particle network background · Custom cursor · Smooth animations

---

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| HTML5 | Structure and content |
| CSS3 | Styling, animations, scroll-reveal |
| Vanilla JavaScript | Particle canvas, cursor, IntersectionObserver |
| Google Fonts | Syne · DM Mono · DM Sans |
| Vercel | Hosting and auto-deployment |

**Zero dependencies.** No frameworks, no build tools, no npm. Just one `index.html` file.

---

## ✨ Features

- **Animated particle network** — canvas-based background with connected nodes
- **Custom cursor** — dot + ring that follows mouse movement with smooth lag
- **Scroll-reveal animations** — sections fade and slide in as you scroll
- **Live project cards** — each card links directly to the GitHub repo
- **Responsive layout** — works on desktop and mobile
- **Single-file deploy** — entire site is one HTML file, no build step needed

---

## 📁 Sections

| Section | Content |
|---|---|
| Hero | Name, role, stats (3K+ apps, 99%+ uptime, 19mo, 8.61 CGPA), CTAs |
| Experience | PayPal via TCS — Observability Platform Engineer (Aug 2024 – Present) |
| Projects | 7 project cards with GitHub links (see below) |
| Certifications | AWS Cloud Practitioner, Data Analyst Bootcamp, B.Tech AI & DS |
| Contact | Email and GitHub links |

---

## 📂 Projects Featured

| Project | Tools | GitHub |
|---|---|---|
| Nashville Housing Data Cleaning | SQL | [→ Repo](https://github.com/VishnuVasi/Nashville-Housing-Data-Cleaning-project/tree/main) |
| Bike Buyers Sales Analysis | Excel, Dashboard | [→ Repo](https://github.com/VishnuVasi/-Bike-Buyers-Sales-Analysis-Excel-Dashboard) |
| Tableau Dashboards Portfolio | Tableau | [→ Repo](https://github.com/VishnuVasi/-Tableau-Dashboards-Portfolio) |
| Data Professional Survey Breakdown | Power BI, DAX | [→ Repo](https://github.com/VishnuVasi/Data-Professional-Survey-Breakdown-Power-BI-Dashboard) |
| Customer Call List Data Cleaning | Python, Pandas | [→ Repo](https://github.com/VishnuVasi/-Customer-Call-List-Data-Cleaning-in-Python-Pandas-) |
| Web Scraping — Universities in India | BeautifulSoup, Python | [→ Repo](https://github.com/VishnuVasi/-Web-Scraping-List-of-Universities-in-India-Wikipedia-) |
| World Population Analysis | Pandas, Seaborn, EDA | [→ Repo](https://github.com/VishnuVasi/World-Population-Analysis) |

---

## 🚀 Deploy Your Own

### Option 1 — Vercel (recommended, free)

1. Fork or clone this repo
2. Go to [vercel.com](https://vercel.com) → sign in with GitHub
3. Click **Add New Project** → select this repo → click **Deploy**
4. Done — live URL in ~30 seconds

Every push to `main` auto-redeploys.

### Option 2 — GitHub Pages

1. Go to repo **Settings → Pages**
2. Set source to **Deploy from branch → main → / (root)**
3. Save — live at `https://vishnuvasi.github.io/portfolio`

### Option 3 — Run locally

```bash
# No install needed — just open the file
open index.html
# or
python -m http.server 8000  # then visit http://localhost:8000
```

---

## 📁 Project Structure

```
portfolio/
│
└── index.html    # Entire site — HTML + CSS + JS in one file
```

---

## 🎨 Customisation

All design tokens are CSS variables at the top of the `<style>` block:

```css
:root {
  --bg: #080c14;        /* page background */
  --accent: #00e5ff;    /* cyan highlight colour */
  --accent2: #7c3aed;   /* purple accent */
  --accent3: #f59e0b;   /* amber accent (dates, tags) */
  --text: #e2e8f0;      /* body text */
  --card: #111827;      /* card backgrounds */
}
```

To update projects, find the `#projects` section and edit the `.project-card` anchor tags — change the `href`, icon emoji, tags, title, and description.

---

## 👨‍💻 About Me

**Vasanth M** — Observability Platform Engineer @ PayPal (via TCS), Chennai, India.
Targeting Business Intelligence and Cloud/Data Engineering roles.

- 📧 vishnuvasanth9669@gmail.com
- 💻 [github.com/VishnuVasi](https://github.com/VishnuVasi)
