Amogh Sutar | Portfolio

Personal portfolio of Amogh Sutar, a first-year B.Tech CSE student at Indira University.

Live site: https://personal-portfolio-studio-96.lovable.app

Sections
About: course, semester, university and hobbies
Skills: C Programming, Generative AI, Digital Productivity Tools, SQL, Python
Projects: ScamSentry AI, an intelligent digital scam detection system (video demo and poster)
Certifications: Forage job simulations (BCG X, Commonwealth Bank, British Airways, Deloitte, Tata)
Contact: GitHub, LinkedIn and a contact form
Tech stack
React + TypeScript
TanStack Start / Router / Query
Tailwind CSS v4 with shadcn/ui (new-york style, slate base, lucide icons)
Project structure
components.json              shadcn/ui configuration
tsconfig.json                TypeScript configuration
src/
  styles.css                 Tailwind v4 entry and design tokens
  routes/
    index.tsx                Home route and page metadata
  components/portfolio/
    content.ts               All site content (links, skills, projects, certificates, hero)
    Sections.tsx             About, Skills, Projects, Certifications, Contact sections
    ContactForm.tsx          Contact form with validation and a spam trap field
Editing content

Almost all text lives in src/components/portfolio/content.ts. Update the arrays there (for example CERTIFICATIONS) to add or change entries.

Links
GitHub: https://github.com/amoghxdev
LinkedIn: https://www.linkedin.com/in/amogh-sutar-3348b442b/
