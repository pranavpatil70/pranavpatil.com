# Pranav Patil Portfolio Creation Guidelines

## 🌟 Project Vision
**Goal:** Build a single-page anime-inspired portfolio website for **Pranav Patil**, themed around *Attack on Titan*. It should look cinematic yet professional, blending anime-style visuals with a developer portfolio aesthetic.

**Tech Stack:** React (Vite or Next.js), Tailwind CSS, Aeternity UI, ReactBits, Framer Motion, Lottie.

**Deployment:** Vercel or Netlify.

---

## 🎨 Design & Theme
- **Inspiration:** Attack on Titan (dark, powerful, cinematic)
- **Palette:** Black, gray, deep red accents
- **Typography:** "Bebas Neue" (headings) + "Inter" (body)
- **Textures:** Mist, dust, titan wall patterns
- **Cursor:** ODM gear/sword trail effect

---

## 🔧 Project Structure
```
pranav-portfolio/
│
├── src/
│   ├── assets/               # images, lottie, textures
│   ├── components/           # Aeternity + custom components
│   ├── sections/
│   │   ├── Hero.jsx
│   │   ├── About.jsx
│   │   ├── Projects.jsx
│   │   ├── Experience.jsx
│   │   ├── Skills.jsx
│   │   └── Contact.jsx
│   ├── App.jsx
│   └── index.css
└── package.json
```

---

## 🔥 Section Breakdown

### 1. Hero Section
- Full-screen anime intro feel
- Background: Titan wall parallax with mist
- Text: Typing animation – “Pranav Patil — The Engineer Who Builds Beyond the Walls”
- Components: `HeroHeader`, `GradientButton`, `NeonText`
- CTA Buttons: *View My Work*, *Download Resume*

### 2. About Section
- Left: stylized portrait with anime shading filter
- Right: Summary text from resume (AI & DS student, startup experience, ambassador)
- Glow border hover animation
- Framer Motion fade-in

### 3. Projects Section
- 3 Main Projects:
  - **Humanize AI** – AI-powered text humanizer
  - **JoinVEDA** – Gamified math learning
  - **Magnitude (FinWise)** – Fintech analytics dashboard
- Use `Card` components (ReactBits) with hover tilt
- Modal popup for project details & tech stack badges

### 4. Experience Section
- Timeline format using Aeternity `Timeline` component
- Entries:
  - Google Gemini AI Student Ambassador
  - Software Developer Intern @ Adhyatmic Solutions
- Add tech/company icons

### 5. Skills Section
- Animated grid or radar chart
- Categories: Languages, Frameworks, AI/ML, Tools
- Hover = show proficiency (e.g., Python 90%)

### 6. Contact Section
- Contact form (Aeternity `ContactForm`)
- Links: GitHub, LinkedIn, Email
- Footer quote: *“Those who rise above limits... build their own freedom.”*

---

## 🖌️ Animations & Interactions
- Framer Motion for transitions
- Parallax.js for scroll depth
- Scroll progress bar at top
- GSAP or CSS sword-trail cursor
- Lottie animation: Titan eyes opening on load

---

## 🔍 Content Source (from Resume)
- Name, contact, and portfolio links
- Work experience and project details
- Skills, certifications, and education

---

## 🚀 Deployment Checklist
1. Test responsiveness (mobile-first)
2. Add SEO meta tags and OG image
3. Optimize assets with lazy loading
4. Deploy on Vercel
5. Connect domain: **www.pranavpatil.com**

---

## 🔖 Optional Add-ons
- Konami code Easter egg → Titan roar or background animation
- Dark/light mode toggle (ODM gear icon)
- GrodAI-powered chatbot assistant pop-up

---

## 📄 Expected Output
1. Complete React project folder with all sections integrated
2. Anime visuals + professional layout
3. Smooth scroll and animations
4. Resume content embedded dynamically
5. Live deployed version accessible via `www.pranavpatil.com`

---

**End of Guidelines.**

