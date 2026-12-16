# Nikhil Khanal · Portfolio

My personal website: research in AI for cybersecurity, products I've built, client design work, and my experience in teaching, design and project management.

**Live site:** [nikhilportfolio-omega.vercel.app](https://nikhilportfolio-omega.vercel.app)

**Design portfolio:** [sites.google.com/view/nikhilkhanal](https://sites.google.com/view/nikhilkhanal/home) (UI/UX case studies and graphics)

## What's on the site

| Section | What it shows |
| --- | --- |
| Research | Cipher identification and data leakage (CS 6210), Smelly Skills (CS 5050), and the healthcare record-keeping study |
| Work | Harold & Crew, the appointment system, OS from scratch, the text classifier, and smaller builds, each with live and code links |
| Design | Client UI/UX projects from Amoeba Labs, linking to the full case studies |
| Experience | Teaching, the Studio School fellowship, design and project management roles, education and leadership |
| About | A short introduction and skills |
| Contact | Email, phone, LinkedIn and GitHub, plus the CV |

Two document pages sit alongside the home page:

- `bajra.html`: project management documents and weekly presentations from my Bajra Technologies traineeship
- `college-projects.html`: undergraduate reports and presentations

## How it's built

Plain HTML, one CSS file and a few lines of JavaScript. There is no framework and no build step, so the site loads fast and is easy to edit.

```
index.html               Home page
bajra.html               Bajra traineeship documents
college-projects.html    Undergraduate reports
assets/
  site.css               All styles (colors and fonts are variables at the top)
  site.js                Mobile menu, section highlighting and scroll fade-ins
  fonts/                 Self-hosted font files
  favicon.svg
  Nikhil-Khanal-CV.pdf   Current CV
  img/                   Portrait (nikhil.webp) and project screenshots
vercel.json              Redirects old CV links to the current CV
```

Headings use Instrument Serif and body text uses Karla. Both are open source (SIL Open Font License) and served from `assets/fonts/`, so the site makes no outside font requests. The layout adapts to phones, tablets and desktops, and the fade-in animations switch off for anyone who has reduced motion turned on.

## Run it locally

Any static server works. With Python installed:

```bash
git clone https://github.com/iamnikhil7/Portfolio.git
cd Portfolio
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Updating it

- **New CV:** replace `assets/Nikhil-Khanal-CV.pdf` and keep the same file name, so every link keeps working.
- **New project:** copy one `<article class="project">` block in `index.html` and add a screenshot to `assets/img/`.
- **Colors or fonts:** change the variables at the top of `assets/site.css`.

## Deployment

The site is hosted on Vercel and redeploys automatically whenever `main` changes.

## Contact

[khanaln@bgsu.edu](mailto:khanaln@bgsu.edu) · [LinkedIn](https://www.linkedin.com/in/iamnikhilkhanal7/) · [GitHub](https://github.com/iamnikhil7)
