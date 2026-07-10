# prajaktamane.com

Personal portfolio site for Prajakta Mane, Senior Data Analyst.

Live at [prajaktamane.com](https://prajaktamane.com).

## Stack

- Static HTML, CSS, and vanilla JS. No framework, no build step.
- Google Fonts: Newsreader, Inter, JetBrains Mono.
- Hosted on Vercel with Cloudflare DNS.

## Structure

```
.
├── index.html                     Homepage: hero, about, case studies, contact
├── case-studies/
│   └── nhtsa-kia-theft.html      Case study #1: DiD + event study analysis
├── assets/
│   ├── css/style.css              Design system + component styles
│   ├── js/main.js                 Nav scroll state + mobile menu
│   ├── images/                    Photos and chart figures
│   ├── resume.pdf                 Current résumé
│   └── nhtsa_kia_theft_did_analysis.ipynb   Reproducible notebook for case #1
└── README.md
```

## Local preview

```
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Design notes

- Palette extends the color scheme from the NHTSA analysis charts (deep charcoal background, red / blue / amber accents from the chart annotations).
- The "annotation" motif (thin dashed markers, monospace labels) is carried through the site as a signature detail tying the page design to the analytical work it presents.
- Typography: Newsreader for display (warm editorial serif), Inter for body, JetBrains Mono for data and section labels.

## Deployment

Auto-deploys to Vercel on push to `main`. Custom domain configured in Vercel dashboard.
