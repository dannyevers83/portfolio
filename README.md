# Danny Evers — Aspiring Security Analyst

A portfolio documenting my transition from BIM engineering to cybersecurity. I work as a BIM engineer at Klictet and learn cybersecurity through hands-on labs on [TryHackMe](https://tryhackme.com/).

## Website

- [dannyevers.xyz](https://dannyevers.xyz/)
- [Netlify address](https://dannye-portfolio.netlify.app/)

## Features

- About, Experience, Training, Certifications, Write-ups, and Contact sections
- Clickable GitHub star count for the write-ups repository, loaded from the GitHub API and cached for 15 minutes per browser session
- Badge cards in the Certifications section that link to Credly for verification
- Responsive layouts for mobile, tablet, and desktop
- Sticky section headings on smaller screens and a sticky introduction on desktop
- Internal navigation with smooth scrolling
- Active section indicators in the desktop navigation that follow scrolling, with `aria-current` for assistive technology
- Links to GitHub, LinkedIn, TryHackMe and email, plus a Contact section
- Custom favicon in several sizes (including 48px multiples for Google Search) and a back-to-top button
- A small easter egg for curious visitors: a console hint that leads to a mini capture-the-flag challenge
- Accessible names for icon links
- A keyboard skip link, visible link focus styles, and section headings available to screen readers on desktop
- Semibold links in paragraphs, visible keyboard focus outlines, readable date text, and larger social/back-to-top link targets
- Canonical URL, social sharing metadata with a preview image, and structured public profile information
- A robots.txt file and XML sitemap for search engine discovery
- Only the Inter font weights used by the stylesheet are requested

## Built With

- **HTML5** — page structure and content
- **CSS3** — styling, custom properties, and hover effects
- **JavaScript** — update the current section indicator and fetch the GitHub star count
- **Flexbox and CSS Grid** — layout and alignment
- **Media queries** — responsive styling at 640px and 1024px
- **Google Fonts** — Inter typography
- **Font Awesome** — icons
- **Netlify** — hosting

No framework or build step is required. The page content and links work without JavaScript. Smooth scrolling and the current-section indicator animation respect reduced-motion preferences.

## Accessibility Review

See [audit-report.txt](audit-report.txt) for the accessibility review of an earlier version of the site.

## Search Engine Discovery

The canonical address is `https://dannyevers.xyz/`. The page includes a descriptive title, meta description, Open Graph sharing information, and JSON-LD describing the same public profile shown on the page.

`robots.txt` allows crawling and points to `sitemap.xml`, which lists the homepage and each write-up page. The About, Experience, Training, Certifications, Write-ups, and Contact sections are anchors within that page, so they do not need separate sitemap entries. Submit `https://dannyevers.xyz/sitemap.xml` in Google Search Console after deployment, then inspect the homepage and request indexing. These settings help search engines discover and understand the site; they do not guarantee indexing, rankings, or a rich result.

## Run Locally

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Use the Live Server extension to open `index.html`.

Serve the project folder as the website root so the `/public/` paths work correctly. An internet connection is required to load Google Fonts and Font Awesome.

## Main Files

```text
.
├── favicon.ico
├── index.html
├── script.js
├── styles.css
├── robots.txt
├── sitemap.xml
├── writeups/
│   ├── writeup.css
│   └── pre-security/index.html
├── public/
│   ├── badge-tryhackme-sec0.webp
│   ├── apple-touch-icon.png
│   ├── favicon-32x32.png … favicon-192x192.png
│   └── og-image.png
├── .gitignore
└── README.md
```

## Author

[Danny Evers](https://github.com/dannyevers83) — BIM engineer moving into cybersecurity

## Acknowledgments

Built as a learning project while following a tutorial, with layout and design inspiration from Brittany Chiang's portfolio. The content and project examples describe my own background and work.
