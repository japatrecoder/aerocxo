[README.md](https://github.com/user-attachments/files/26902546/README.md)
# aerocxo.com — Javier Paredes Personal Brand

## Who This Is For

This is the personal brand and website project for **Javier Paredes**, a senior aviation and airline technology executive. The site lives at **aerocxo.com** and serves as his professional digital presence — a hub for his bio, expertise, thought leadership, and published articles.

If you're a developer, designer, or AI tool working on this project, this document gives you everything you need.


## Brand Identity

### Positioning

Javier's core differentiator is the **dual perspective** — 20+ years spanning both the airline-operator side (Iberia/IAG) and the vendor/consulting side (Sabre Airline Solutions). This combination is genuinely rare in the industry and anchors all messaging.

**One-line positioning:** Senior aviation technology executive bridging airlines and technology, from strategy to delivery.

### Brand Symbol

The **Bridge Compass** — a compass rose where each cardinal point is a bridge arch converging on a centre diamond. It represents the dual perspective: navigating between airline operations and technology.

### Visual Identity

| Element | Value |
|---------|-------|
| Primary colour (Navy) | `#1B2A4A` |
| Deep navy | `#0F1B33` |
| Accent colour (Gold) | `#C9A84C` |
| Gold light | `#D4B96A` |
| Background (Cream) | `#F8F6F1` |
| Heading typeface | Playfair Display (400, 500, 600) |
| Body typeface | Inter (300, 400, 500, 600) |
| Border radius | 8px |
| Max content width | 1100px |

The gold-on-navy palette is the signature colourway. The cream background provides warmth without feeling promotional.

### Tone of Voice

**Authoritative and understated.** Calibrated for the Swiss/European executive market.

What this means in practice:
- Let achievements speak without superlatives or promotional language
- Factual, confident statements over enthusiasm
- "Delivered" not "crushed it." "Led" not "spearheaded"
- No buzzword stacking. Use industry terminology precisely
- British English spelling (programme, colour, organisation) for international market credibility

### Expertise Areas

**Functional expertise:** Strategy, Consulting, Technology & AI-led Business Transformation

**Domain expertise:** Network Planning, Modern Airline Retailing, Revenue Management, Mergers & Acquisitions

**Additional domains:** PSS migration, Offer & Order / NDC, OOSD, post-merger technology integration

### Key Facts

- Based in Lausanne, Switzerland
- Trilingual: English, Spanish, French
- Currently Head of Consulting, Airline IT at Sabre (Senior Director level)
- Leads a 40+ person global practice, delivery across 50+ countries
- Notable engagements: Air India, IAG (British Airways, Iberia), Avianca/Abra Group
- Email: javierparedes@aerocxo.com
- LinkedIn: linkedin.com/in/javierparedestrejo/


## Project Files

```
BIO javier/
├── javier-paredes.html          ← The website (single self-contained HTML file)
├── README.md                    ← This file
├── CLAUDE.md                    ← AI agent context file
├── WordPress-Paste-Guide.md     ← Step-by-step for deploying on WordPress
└── WORDPRESS-SETUP-GUIDE.md     ← Full WordPress setup with articles CMS
```

### The Website

`javier-paredes.html` is a complete, self-contained single-file website. All CSS, JavaScript, and SVGs are inline — no external dependencies except Google Fonts (Inter, Playfair Display).

**Sections:**
1. Navigation (fixed, with Bridge Compass logo and aerocxo.com branding)
2. Hero (positioning statement, meta info, CTAs)
3. About (dual perspective narrative + stat cards)
4. Expertise (two-column layout: Functional + Domain)
5. Achievements (4 programme highlights on navy background)
6. Insights (articles/white papers hub with category filtering)
7. Perspectives (3 thought leadership focus areas)
8. Testimonials (2 placeholder cards — need real quotes)
9. Contact (LinkedIn + email)
10. Footer

**Features:**
- Fully responsive (desktop, tablet, mobile)
- Mobile hamburger menu
- Scroll-triggered fade-up animations
- Active nav link highlighting on scroll
- Article category filtering (All / Articles / White Papers / Opinion)
- Accessible (semantic HTML, aria labels, prefers-reduced-motion support)


## How to Update Content

### Changing text
Open `javier-paredes.html` in any text editor. Find the text you want to change and edit it directly.

### Adding a real LinkedIn article
Search for `href="#"` in the file. Each `#` is a placeholder link on an article card. Replace with the actual LinkedIn article URL:
```html
<a href="https://www.linkedin.com/pulse/your-article-javier-paredes/" class="article-card" ...>
```

To change the article title, edit the `<h3>` inside the card. To change the summary, edit the `<p>`.

### Adding a new article card
Copy an existing `<a class="article-card" ...>...</a>` block, paste it inside the `<div class="articles-grid">`, and update the title, summary, link, and `data-category` attribute (options: `article`, `whitepaper`, `opinion`).

### Replacing testimonial placeholders
Search for "Name and title to be added" and replace the placeholder quotes, names, and titles with real ones.


## Deployment

### Option A: Netlify (recommended, free)
1. Rename file to `index.html`
2. Drag and drop onto netlify.com dashboard
3. Point aerocxo.com DNS to Netlify

### Option B: WordPress
See `WordPress-Paste-Guide.md` for the quick paste method, or `WORDPRESS-SETUP-GUIDE.md` for the full CMS setup.

### Option C: Any static host
Upload `index.html` to GitHub Pages, Vercel, Cloudflare Pages, or any web server. No build step needed.
