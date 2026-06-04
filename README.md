# 🚀 Rajesh Chowdary — DevOps & Cloud Engineer Portfolio

<div align="center">

![Portfolio Preview](https://img.shields.io/badge/Status-Live-brightgreen?style=for-the-badge&logo=vercel)
![Next.js](https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=for-the-badge&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38bdf8?style=for-the-badge&logo=tailwindcss)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-ff0055?style=for-the-badge&logo=framer)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**A premium, production-ready developer portfolio for DevOps & Cloud Engineers.**

[🌐 Live Demo](#) • [📧 Contact](mailto:rajeshchowdary@email.com) • [💼 LinkedIn](#) • [⚡ LeetCode](#)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#️-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Customization Guide](#-customization-guide)
- [Deployment](#-deployment)
- [SEO & Performance](#-seo--performance)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

A **premium, recruiter-focused portfolio website** built for aspiring DevOps and Cloud Engineers. Designed to impress technical recruiters at product-based companies with:

- ⚡ **Blazing fast** performance (Next.js App Router + static optimization)
- 🌙 **Dark/Light mode** with seamless transitions
- 🎨 **Cyber-industrial aesthetic** — deep blacks, electric cyan/teal, sharp geometry
- 📱 **Fully responsive** — looks perfect on all devices
- 🔒 **Production-ready** architecture with TypeScript & clean code

---

## ✨ Features

| Section | Description |
|---|---|
| 🏠 **Hero** | Animated typing effect, terminal simulation, stats counter, CTA buttons |
| 👤 **About** | Professional bio, education card, interests, highlight cards |
| 🛠️ **Skills** | Animated skill bars, tabbed categories, tech ecosystem cloud |
| 📂 **Projects** | Filterable project cards with status badges, GitHub + demo links |
| 💻 **Coding Profiles** | LeetCode stats, GitHub activity, LinkedIn card |
| 💼 **Experience** | Timeline layout with achievements, tech tags, internship details |
| 🏛️ **Leadership** | CSI Chapter Coordinator showcase, leadership competencies |
| 📬 **Contact** | Contact form, social links, availability status |
| 🔄 **Loading Screen** | Custom animated boot sequence |

### Additional Highlights
- ✅ Scroll animations (Framer Motion)
- ✅ Dark/Light theme toggle
- ✅ Animated skill progress bars
- ✅ SEO meta tags + Open Graph
- ✅ Custom scrollbar styling
- ✅ Glass morphism effects
- ✅ TypeScript throughout
- ✅ Reusable component system
- ✅ Mobile-first responsive grid
- ✅ Smooth scrolling with active nav highlighting

---

## 🛠️ Tech Stack

| Technology | Purpose | Version |
|---|---|---|
| **Next.js** | React framework with App Router | 14.2.5 |
| **TypeScript** | Type safety throughout | 5.x |
| **Tailwind CSS** | Utility-first styling | 3.4.x |
| **Framer Motion** | Animations & transitions | 11.x |
| **next-themes** | Dark/light mode management | 0.3.x |
| **react-type-animation** | Typing effect in Hero | 3.x |
| **react-countup** | Animated number counters | 6.x |
| **react-intersection-observer** | Scroll-triggered animations | 9.x |
| **Lucide React** | Icon library | 0.383 |

---

## 📁 Project Structure

```
rajesh-chowdary-portfolio/
├── public/
│   ├── profile.jpg           ← Add your professional photo here
│   ├── resume.pdf            ← Add your resume here
│   ├── og-image.jpg          ← Add Open Graph image (1200x630)
│   └── projects/
│       ├── project1.jpg      ← Project screenshots
│       ├── project2.jpg
│       └── project3.jpg
│
├── src/
│   ├── app/
│   │   ├── globals.css       ← Design tokens, animations, base styles
│   │   ├── layout.tsx        ← Root layout with SEO metadata
│   │   └── page.tsx          ← Main page assembling all sections
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.tsx    ← Responsive navbar with theme toggle
│   │   │   └── Footer.tsx    ← Footer with links and branding
│   │   │
│   │   ├── sections/
│   │   │   ├── Hero.tsx          ← Hero with typing effect & terminal
│   │   │   ├── About.tsx         ← About me & education
│   │   │   ├── Skills.tsx        ← Tabbed skill bars & tech cloud
│   │   │   ├── Projects.tsx      ← Filterable project cards
│   │   │   ├── CodingProfiles.tsx← LeetCode, GitHub, LinkedIn stats
│   │   │   ├── Experience.tsx    ← Timeline internship section
│   │   │   ├── Leadership.tsx    ← CSI Chapter Coordinator
│   │   │   └── Contact.tsx       ← Contact form & social links
│   │   │
│   │   └── shared/
│   │       ├── LoadingScreen.tsx ← Custom boot animation
│   │       ├── SectionHeading.tsx← Reusable section titles
│   │       └── ScrollReveal.tsx  ← Scroll animation wrapper
│   │
│   ├── lib/
│   │   ├── constants.ts      ← ⭐ ALL YOUR DATA LIVES HERE
│   │   └── utils.ts          ← Utility functions (cn, etc.)
│   │
│   └── types/
│       └── index.ts          ← TypeScript interfaces
│
├── .env.example              ← Environment variable template
├── .gitignore
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18.17+ ([Download](https://nodejs.org))
- **npm** 9+ or **yarn** 1.22+
- **Git** ([Download](https://git-scm.com))

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/portfolio.git
cd portfolio

# 2. Install dependencies
npm install

# 3. Copy environment variables
cp .env.example .env.local

# 4. Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
# Build
npm run build

# Start production server
npm start

# Check for linting errors
npm run lint
```

---

## ✏️ Customization Guide

### Step 1 — Update Your Info (Most Important!)

Open **`src/lib/constants.ts`** and update every field:

```typescript
export const SITE_CONFIG = {
  name: "Your Name",
  title: "Your Title",
  email: "your@email.com",
  github: "https://github.com/yourusername",
  linkedin: "https://linkedin.com/in/yourusername",
  leetcode: "https://leetcode.com/yourusername",
  githubUsername: "yourusername",
  resumeUrl: "/resume.pdf",          // Add resume to /public
  siteUrl: "https://your-domain.com",
};
```

### Step 2 — Add Your Photos

Place these files in the `/public` folder:
- `profile.jpg` — Your professional headshot (recommended: 400×400px)
- `resume.pdf` — Your latest resume
- `og-image.jpg` — Open Graph preview image (1200×630px)
- `projects/project1.jpg` — Screenshot of Project 1
- `projects/project2.jpg` — Screenshot of Project 2
- `projects/project3.jpg` — Screenshot of Project 3

### Step 3 — Update Projects

In `constants.ts`, update the `PROJECTS` array:

```typescript
export const PROJECTS = [
  {
    id: 1,
    title: "Your Project Name",
    description: "What it does and what problem it solves.",
    image: "/projects/project1.jpg",
    tech: ["Docker", "Kubernetes", "AWS"],
    github: "https://github.com/you/project",
    live: "https://yourproject.com",
    featured: true,
    status: "Completed",
    category: "DevOps",
  },
  // ...more projects
];
```

### Step 4 — Update Experience

```typescript
export const EXPERIENCE = [
  {
    role: "DevOps Intern",
    company: "Company Name",
    companyUrl: "https://company.com",
    location: "Hyderabad, India",
    duration: "June 2024 – August 2024",
    achievements: [
      "What you accomplished...",
    ],
    tech: ["Docker", "Jenkins"],
  },
];
```

### Step 5 — Update Education

```typescript
export const EDUCATION = [
  {
    degree: "Bachelor of Technology (B.Tech)",
    branch: "Computer Science & Engineering",
    college: "GMR Institute of Technology (GMRIT)",
    duration: "2021 – 2025",
    cgpa: "8.5 / 10",
  },
];
```

### Step 6 — Customize Colors (Optional)

Edit CSS variables in `src/app/globals.css`:

```css
.dark {
  --accent-primary: #00D9FF;   /* Main cyan accent */
  --accent-green: #00FF94;     /* Green accent */
  --bg-primary: #020408;       /* Dark background */
}
```

### Step 7 — Set Up Contact Form

For real email delivery, integrate [EmailJS](https://www.emailjs.com) (free tier available):

```bash
npm install @emailjs/browser
```

Then update `Contact.tsx` with your EmailJS credentials from `.env.local`.

---

## 🌐 Deployment

### Option 1: Vercel (Recommended — Free)

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel

# Follow the prompts — it auto-detects Next.js
```

Or connect your GitHub repo directly at [vercel.com](https://vercel.com).

### Option 2: Netlify

```bash
# Build the project
npm run build

# Deploy the .next/out folder to Netlify
# Or use netlify.toml:
```

```toml
[build]
  command = "npm run build"
  publish = ".next"

[[plugins]]
  package = "@netlify/plugin-nextjs"
```

### Option 3: GitHub Pages (with static export)

Add to `next.config.ts`:
```typescript
const nextConfig: NextConfig = {
  output: "export",
  // ...
};
```

Then deploy the `out/` folder.

### Custom Domain (Optional)

1. Buy a domain (e.g., `rajeshchowdary.dev`) at [Namecheap](https://namecheap.com) or [GoDaddy](https://godaddy.com)
2. In Vercel: Settings → Domains → Add Domain
3. Update DNS records as instructed
4. Update `SITE_CONFIG.siteUrl` in `constants.ts`

---

## 🔍 SEO & Performance

### Built-in SEO Features
- ✅ `<title>` and `<meta description>` per page
- ✅ Open Graph tags for social sharing
- ✅ Twitter Card tags
- ✅ Structured data (JSON-LD — add manually for extra boost)
- ✅ `robots` meta for Googlebot
- ✅ `sitemap.xml` (add `/app/sitemap.ts` for auto-generation)
- ✅ Semantic HTML throughout

### Performance Tips
- 🖼️ Use `.webp` format for all images
- 📦 Keep bundle size small — only import what you use
- 🔤 Fonts are loaded from Google Fonts CDN with `display=swap`
- ⚡ Next.js automatic code splitting & image optimization

### Add a Sitemap

Create `src/app/sitemap.ts`:
```typescript
import { MetadataRoute } from "next";

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: "https://your-domain.com",
      lastModified: new Date(),
      priority: 1,
    },
  ];
}
```

---

## 🤝 Contributing

This is a personal portfolio, but improvements are welcome!

1. Fork the repository
2. Create your branch: `git checkout -b feature/improvement`
3. Commit your changes: `git commit -m 'Add some improvement'`
4. Push to the branch: `git push origin feature/improvement`
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

Feel free to use this as a base for your own portfolio — just update the content with your own information!

---

## 🙏 Acknowledgements

- [Next.js](https://nextjs.org) — The React framework
- [Framer Motion](https://www.framer.com/motion/) — Animation library
- [Tailwind CSS](https://tailwindcss.com) — Utility-first CSS
- [Lucide Icons](https://lucide.dev) — Beautiful icons
- [Google Fonts](https://fonts.google.com) — Syne, DM Sans, JetBrains Mono

---

<div align="center">

**Made with ❤️ by [Rajesh Chowdary](https://github.com/rajeshchowdary)**

*Aspiring DevOps & Cloud Engineer | GMRIT | CSI Coordinator*

⭐ Star this repo if you found it helpful!

</div>
