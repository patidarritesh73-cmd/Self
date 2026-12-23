# Ritesh Patidar — Developer Portfolio

A responsive personal portfolio built with semantic HTML5, CSS3, and vanilla JavaScript. No build step or package dependencies are required.

## Run locally

Open `index.html` in a browser, or open the `Portfolio` folder in VS Code and use the Live Server extension to preview the site at a local URL.

## Project structure

```text
Portfolio/
  index.html
  index.css
  script.js
  Developer.webp
  resume.pdf
  certificates/
    nptel-dbms.pdf
    nptel-soft-skills.pdf
```

The site includes Ritesh Patidar's verified professional profile, education status, categorized technical skills, CareerConnect, Smart Expense Manager, Social Media Application, internship, certifications, resume download, and contact links. The latest resume and certificate PDFs are local assets linked from the page.

## Deploy to Vercel

1. Import the GitHub repository `patidarritesh73-cmd/Self` into Vercel.
2. Set **Root Directory** to `Portfolio`.
3. Select **Other** as the framework preset.
4. Leave the build and install commands empty; this site has no build step.
5. Set the output directory to `.` so Vercel serves `index.html` and its sibling assets from the portfolio folder.
6. Deploy, then verify the site, resume download, certificate PDFs, and external project links on the generated URL.

No secrets or environment variables are needed. Deployments should be started from the Vercel dashboard only after reviewing the selected repository and root directory.
