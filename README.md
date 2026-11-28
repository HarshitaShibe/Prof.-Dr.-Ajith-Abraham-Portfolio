<div align="center">

<h1>Prof. Dr. Ajith Abraham — Academic Portfolio</h1>

<p><em>Academic portfolio with verified publication links, citation counts, a media wall and a gallery.</em></p>

<p>
  <a href="https://dr-ajith-abraham-portfolio.vercel.app"><img src="https://img.shields.io/badge/website-live-1F3A93?style=flat&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <img src="https://img.shields.io/badge/React-19.2-087EA4?style=flat&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-6.0-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-8.3-646CFF?style=flat&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Node.js-data_scripts-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Python-CV_parser-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/deployed_on-Vercel-000000?style=flat&logo=vercel&logoColor=white" alt="Vercel" />
  <img src="https://img.shields.io/badge/license-all_rights_reserved-555555?style=flat" alt="License" />
</p>

<p>
  <a href="https://dr-ajith-abraham-portfolio.vercel.app">Live Site</a> &nbsp;•&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;•&nbsp;
  <a href="#getting-started">Getting Started</a> &nbsp;•&nbsp;
  <a href="#updating-content">Updating Content</a> &nbsp;•&nbsp;
  <a href="#designed--developed-by">Author</a>
</p>

</div>

---

This is the official academic portfolio of **Prof. Dr. Ajith Abraham**, Vice Chancellor of Sai University, Chennai, and Founding Director of Machine Intelligence Research Labs (MIR Labs).

Showcasing more than 1,500 publications by hand isn't practical, so this site builds the publication list straight from the CV. It checks every link and citation count against Crossref, Unpaywall, Google Scholar and OpenAlex, and never guesses: uncertain matches are left out for review.

> I designed, developed and deployed this website as an **SDE Intern at Greenbit Solutions**. It was a client project for **Prof. Dr. Ajith Abraham**, and I handled it end to end: the **UI/UX design**, the **development**, the **data pipeline** and the **deployment** to production.

<p align="center"><img src="docs/screenshots/home.webp" alt="Portfolio home page" width="100%" /></p>

---

## Features

- **Verified publication library**: more than 1,500 entries parsed from the CV, covering journals, conferences, books, chapters and edited volumes
- **Verified links and citations**: DOI, free-PDF and citation counts are shown only when the match is confident, and never guessed
- **Publications explorer**: search, filters for type, year and access, sorting, and charts
- **Most Cited**: the top papers by Google Scholar citations, grouped by research domain
- **Journals & Publishers**: his most-cited work in IEEE, Elsevier and Springer journals, using source-backed numbers from OpenAlex
- **Citation metrics**: Google Scholar, Scopus and Web of Science cards that link to his profiles
- **Media & Gallery**: a drifting photo wall, Watch & Follow cards and a gallery strip
- **UI/UX**: a custom blue design system, shader and WebGL backgrounds, smooth page transitions and a fully responsive layout
- **Accessible**: keyboard friendly, with support for reduced motion

### Pages

Home · Career & Leadership · Research · Funding · Entrepreneurship · Publications · Journals & Publishers · Most Cited · Media & Gallery · Contact

---

## Screenshots

### Home

| Biography & Academic Journey | Career & Leadership |
|---|---|
| ![Biography](docs/screenshots/biography.webp) | ![Career & Leadership](docs/screenshots/career.webp) |

### Research & Publications

| Research in Action | Publications |
|---|---|
| ![Research](docs/screenshots/research.webp) | ![Publications](docs/screenshots/publications.webp) |

| Most Cited Research Papers | Journals & Publishers |
|---|---|
| ![Most Cited](docs/screenshots/most-cited.webp) | ![Journals & Publishers](docs/screenshots/journals.webp) |

### Media, Contact & Mobile

| Moments & Milestones | Contact |
|---|---|
| ![Media & Gallery](docs/screenshots/media.webp) | ![Contact](docs/screenshots/contact.webp) |

<p align="center"><img src="docs/screenshots/mobile-home.webp" alt="Mobile view" width="260" /></p>

---

## Tech Stack

| Layer | Tools |
|---|---|
| Framework | React 19, TypeScript, Vite |
| Animation | Framer Motion / Motion, GSAP |
| Graphics | OGL (WebGL), `@paper-design/shaders-react` |
| Icons | Lucide React |
| Data pipeline | Node.js scripts, Python (PyMuPDF) |
| Data sources | Crossref, Unpaywall, Google Scholar, OpenAlex |
| Hosting | Vercel |

---

## Data Flow

```mermaid
flowchart LR
    CV["CV (PDF)"] --> PY["Python + PyMuPDF"] --> PJ["publications.json"]
    PJ --> LK["Links: Crossref + Unpaywall"] --> UI["Publications page"]
    PJ --> CT["Citations: Scholar + OpenAlex"] --> UI
```

---

## Project Structure

```
├── public/
│   ├── Ajith-Abraham-CV.pdf   # Source CV for the publication library
│   ├── wall/                  # Media wall photos
│   ├── papers/                # Author PDFs (shared with permission)
│   └── logos/, sdg/           # Logos and SDG icons
├── scripts/                   # Node/Python scripts: CV parsing, links, citations, journals, tests
├── src/
│   ├── components/            # Pages and sections
│   ├── data/                  # Generated and curated JSON data
│   ├── App.tsx                # Hash-based routing and home page
│   └── main.tsx
└── vite.config.ts
```

---

## Getting Started

**Prerequisites:** Node.js 20+ and npm. You also need Python 3 with PyMuPDF, but only to rebuild the publication data.

```bash
git clone https://github.com/HarshitaShibe/Prof.-Dr.-Ajith-Abraham-Portfolio.git
cd Prof.-Dr.-Ajith-Abraham-Portfolio
npm install
npm run dev
```

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Production build |
| `npm run preview` | Preview the production build locally |
| `npm run publications:update` | Rebuild `publications.json` from the CV (`pip install pymupdf`) |
| `npm run publications:links you@example.org` | Fetch DOI and open-access links |
| `npm run publications:citations you@example.org` | Fetch citation counts (needs `SERPAPI_KEY`) |
| `npm run journals:build` | Rebuild the Journals & Publishers data |
| `npm run network:build` | Rebuild the collaboration network data |
| `npm run test:scripts` | Run the tests for the data scripts |

---

## Updating Content

- **CV:** replace `public/Ajith-Abraham-CV.pdf`, then run the three `publications:*` commands.
- **Photos:** add `N.jpg` to `public/wall/`, then set `TOTAL_PHOTOS` (on the media page) and `PHOTO_COUNT` (in `driftwall.tsx`) to `N`. There are currently 141.
- **Author PDFs:** add the file to `public/papers/` and list it, with its sharing permission, in `src/data/local-papers.json`.

> **Important:** Never commit API keys. Keep `SERPAPI_KEY` in an environment variable.

---

## Designed & Developed by

**Harshita Shibe**, SDE Intern at Greenbit Solutions  
[LinkedIn](https://www.linkedin.com/in/harshita-shibe-a53488327/)

I built this portfolio on my own as a client project for **Prof. Dr. Ajith Abraham**, delivered through Greenbit Solutions:

- **UI/UX design**: the visual identity, the layouts, the motion and the responsive behaviour
- **Development**: the React + TypeScript architecture, all the pages and components, and the shader and WebGL visuals
- **Data pipeline**: parsing the CV, and verifying links and citations against Crossref, Unpaywall, Google Scholar and OpenAlex
- **Deployment**: the production build and hosting on Vercel

---

## License

All content, publications data and photos belong to Prof. Dr. Ajith Abraham. The code was developed by Harshita Shibe through Greenbit Solutions. All rights reserved.

<p align="center"><sub>© Prof. Dr. Ajith Abraham. All rights reserved.</sub></p>
