<div align="center">

# Portfolio Site (v1)

**First version of Quinlan Davis's React portfolio with an interactive project card stack, resume modal, and EmailJS contact form.**

![React 19](https://img.shields.io/badge/React-19.0-149ECA?style=flat-square&logo=react&logoColor=white)
![Create React App](https://img.shields.io/badge/CRA-5.0-09D3AC?style=flat-square&logo=create-react-app&logoColor=black)
![EmailJS](https://img.shields.io/badge/Contact-EmailJS-F97316?style=flat-square)

[What it includes](#what-it-includes) · [Local setup](#local-setup) · [Environment variables](#environment-variables) · [Project structure](#project-structure)

</div>

---

<div align="center">
  <img src="src/assets/portfolio.jpg" alt="Portfolio Site v1 preview" width="760" />
</div>

> [!NOTE]
> This is the original Create React App version of my personal portfolio. Active updates live in the newer Vite version (`portfolio-sitev2`, hosted at [quin.dev](https://quin.dev)).

## What it includes

- **Single-page layout.** `src/App.jsx` renders a scroll progress indicator above the `Navbar`, `Hero`, `About`, `Projects`, `Contact`, and `Footer` sections.
- **Interactive project stack.** `src/components/Projects.jsx` lets visitors drag or step through project cards, filter by `All`, `UI/UX Design`, or `Web Application`, open project detail modals, and view `public/2025Resume.pdf` in a modal.
- **Validated contact form.** `src/components/Contact.jsx` validates fields with `react-hook-form` and `yup`, limits submissions to 3 per minute on the client, and sends messages through `@emailjs/browser`.
- **SEO metadata.** `src/components/SEO.jsx` sets Open Graph tags, Twitter Cards, and Schema.org `Person` JSON-LD with `react-helmet`.
- **Scroll animations.** `src/hooks/useIntersectionObserver.js` reveals sections as they enter the viewport.

## Tech stack

| Package | Role |
| --- | --- |
| React 19.0 and `react-scripts` 5.0.1 | UI components and Create React App build tooling. |
| `@emailjs/browser` 4.4 | Client-side email delivery for the contact form. |
| `react-hook-form` + `yup` | Form state management and schema validation. |
| `react-helmet` 6.1 | Document head tags and structured data. |
| `lucide-react` | Icon set. |

## Local setup

1. Clone the repository and install dependencies.

```bash
git clone https://github.com/QuinOG/portfolio-site.git
cd portfolio-site
npm install
```

2. Copy `.env.example` to `.env` and add your EmailJS credentials.

```bash
cp .env.example .env
```

3. Start the development server on `http://localhost:3000`.

```bash
npm start
```

### Scripts

| Command | Action |
| --- | --- |
| `npm start` | Starts the Create React App dev server (`:3000`). |
| `npm run build` | Builds the production static bundle into `build/`. |
| `npm test` | Launches the Jest test runner. |

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `REACT_APP_EMAILJS_SERVICE_ID` | For contact form | EmailJS service identifier. |
| `REACT_APP_EMAILJS_TEMPLATE_ID` | For contact form | EmailJS email template identifier. |
| `REACT_APP_EMAILJS_PUBLIC_KEY` | For contact form | EmailJS public API key. |

<details>
<summary>Project structure</summary>

```text
portfolio-site/
├── public/
│   ├── 2025Resume.pdf         Resume PDF opened from the Projects section
│   ├── avatar.jpg             Profile photo
│   ├── index.html             HTML shell and metadata
│   ├── manifest.json          Web app manifest
│   ├── robots.txt             Crawler rules
│   └── sitemap.xml            Site map
├── src/
│   ├── assets/                Project thumbnails (NetQuest, ebay, portfolio), avatars, and tech icons
│   ├── components/            About, Contact, Footer, Hero, Navbar, Projects, SEO
│   ├── hooks/                 useIntersectionObserver.js
│   ├── styles/                global.css and per-component stylesheets
│   ├── App.jsx                Main page layout
│   └── index.jsx              React entry point
└── .env.example               EmailJS environment template
```

</details>
