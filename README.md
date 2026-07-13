# Kenny Chesney Official — Fan Site

A single-page artist website with **Music**, **Gallery**, **Tour**, and a **No Shoes Nation** sign-up form,
plus standalone **Terms** and **Privacy Policy** pages. Built as static HTML/CSS/JS — no build step, no
dependencies. It runs by just opening `index.html` in a browser.

## Structure

```
.
├── index.html        # main site (Music / Gallery / Tour / No Shoes Nation form)
├── terms.html        # Terms of Service
├── privacy.html      # Privacy Policy
├── images/           # site photos
│   ├── kenny-1.jpg
│   ├── kenny-2.jpg
│   ├── kenny-residency.jpg
│   └── kenny-noshoes.jpg
├── .gitignore
└── README.md
```

## Run locally

Just open `index.html` in any browser. (The sign-up form's live submit works best when the
site is served over http/https rather than a local `file://` path — see hosting below.)

## Fan sign-up form

The form posts to **Formspree** (`https://formspree.io/f/mnjkezla`) via AJAX, so visitors stay on the
page. Fields: name, email, phone (optional), date of birth (optional), ethnicity (optional), and a required
consent checkbox.

> First-time activation: submit the form once with your own email and click the confirmation link
> Formspree sends. After that, submissions arrive in your Formspree inbox.

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `kenny-chesney-site`).
2. From this folder:

   ```bash
   git init
   git add .
   git commit -m "Initial commit: Kenny Chesney fan site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   choose branch **main** and folder **/ (root)**, then Save.
4. Your site goes live at `https://<your-username>.github.io/<your-repo>/` within a minute or two.

Because the entry file is named `index.html`, GitHub Pages serves it automatically.

## Still to do

- Wire real links for the **Pre-Order**, **Pre-Save / Pre-Add**, and **Watch "Carry On"** buttons.
- Decide behavior for the top **mini-player** (decorative / remove / link to a song).

## Notes

- Contact email used in the legal pages: `hello@noshoes.com`. Operator: Kenny Chesney Fanco.
  Governing law: Tennessee, USA.
- The Terms and Privacy pages are general templates, not legal advice — have a professional review
  them before relying on them, especially since the form collects date of birth and ethnicity.
- Artist name, trademarks, and photographs belong to their respective owners; make sure you have the
  rights to any images before publishing publicly.
