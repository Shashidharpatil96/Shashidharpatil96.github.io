# Shashidhar Patil — Portfolio

**Live site:** https://shashidharpatil96.github.io

The personal portfolio of Shashidhar Patil, a senior full-stack engineer in Bangalore who builds crew scheduling and flight operations software at Delta Air Lines.

A clean, light product-style page on graph-paper framing: a "Hello" intro screen, a mixed-weight headline next to an interactive 3D voxel scene of me at my desk (monitoring dashboards, floating cubes and a little jet circling overhead), grey project cards with simplified UI illustrations, and a floating pill navigation dock.

## Sections

- **Hero:** "I build. I monitor. I fix. I automate." with the voxel desk scene
- **Selected work:** crew scheduling and flight operations apps at Delta, self-rolling-back monitoring, driver scoring from vehicle GPS data (auto insurance), sign-up with video ID and two-factor login (health insurance), and an Angular 6 → 15 banking upgrade for JPMorgan Chase
- **Side projects:** Triova (India-first travel super app, in progress), an AI ticket-triage agent prototype, and this portfolio
- **How I build with AI:** how I use AI day to day, plus my ground rules for using it safely
- **About:** photo, bio and a "Where I've worked" timeline with each company's domain
- **Toolkit:** languages, frameworks (including React.js), cloud, messaging and DevOps tools, plus certification and education
- **FAQ:** "Good to know before you reach out"
- **Contact:** copy-email button, LinkedIn and GitHub

## Built with

- A single self-contained `index.html` with HTML, CSS and JavaScript, and no build step
- [three.js](https://threejs.org/) 0.160 for the voxel scene, loaded from jsDelivr, with soft shadows and an orthographic camera
- The [Inter](https://fonts.google.com/specimen/Inter) font from Google Fonts
- Hosted on GitHub Pages

It works on phones, follows the reduced-motion setting, and still shows all its content if WebGL isn't available.

## Run locally

```bash
git clone https://github.com/Shashidharpatil96/Shashidharpatil96.github.io.git
cd Shashidharpatil96.github.io
python3 -m http.server 8000
# open http://localhost:8000
```

You need an internet connection, because three.js and the font load from CDNs.

## Updating

Edit `index.html` and push to `main`. GitHub Pages redeploys automatically within a minute or two.

## Contact

- Email: shashidhar.star50@gmail.com
- LinkedIn: [shashidhar-patil-33701b131](https://www.linkedin.com/in/shashidhar-patil-33701b131/)
- GitHub: [Shashidharpatil96](https://github.com/Shashidharpatil96)
