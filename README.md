# Vaishnav A — Full Stack + AI/ML Engineer Portfolio

A fast, recruiter-first developer portfolio built with plain **HTML5**, **CSS3**, and **JavaScript**, ready for static deployment on **Vercel**.

- **Role Focus:** Software Engineer, Full Stack Engineer, AI/ML Engineer
- **Location:** Kozhikode, Kerala, India · Open to relocate to **Dubai, UAE**
- **Last Updated:** December 1, 2026

---

## Highlights

- **Recruiter-First Structure:** Hero → Featured Projects (3) → Experience (newest first) → Grouped Skills (`AI/ML`, `GenAI`, `Full stack`) → More Projects → Certifications → Education → Contact → Footer.
- **Featured Projects:**
  1. **PulmoGuard AI** — ViT chest X-ray classifier + Flask/MySQL + ESP32 sensors
  2. **RAG Document & HR Policy Chatbot** — LangChain, ChromaDB, Hugging Face (`all-MiniLM-L6-v2`), Groq, Streamlit
  3. **SmartTrack** — IoT-enabled automated driving test and smart RTO licensing system (Flutter, WebSocket)
- **Light & Dark Mode:** Header theme toggle with `localStorage` persistence and `prefers-color-scheme` support.
- **Accessibility & Performance:** Semantic HTML, skip-to-content link, `:focus-visible` keyboard outlines, `prefers-reduced-motion` support, and `360px` mobile responsiveness.
- **SEO Ready:** Open Graph & Twitter meta tags, `JSON-LD` `Person` schema, `sitemap.xml`, and `robots.txt`.

---

## Project Structure

```text
portfolio/
├── index.html        # Semantic HTML5 markup & JSON-LD Person schema
├── css/
│   └── style.css     # Dark/light theme tokens, layout, and responsive styles
├── js/
│   └── main.js       # Theme toggle, scroll reveal, mobile nav, and mailto contact form
├── sitemap.xml       # Sitemap for search engines
├── robots.txt        # Crawler directives
└── assets/
    ├── cv/           # Downloadable PDF resume (assets/cv/Vaishnav.pdf)
    ├── fonts/        # Font files
    └── images/       # Profile & project images
```

---

## Run Locally

Serve the directory with any static server:

```bash
npx serve .
# or
python -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

---

## Deploy on Vercel

1. Push changes to the `main` branch on GitHub (`github.com/Yyshnav/portfolio`).
2. Import the repository in **Vercel** with Framework Preset **Other** (no build step, output directory `./`).
3. Update the production URL in `sitemap.xml` and `robots.txt` once your Vercel domain is live.

---

## Contact

- **Email:** vaishnavpvtt@gmail.com
- **GitHub:** [github.com/Yyshnav](https://github.com/Yyshnav)
- **LinkedIn:** [linkedin.com/in/vaishnav-a-dev](https://linkedin.com/in/vaishnav-a-dev)
