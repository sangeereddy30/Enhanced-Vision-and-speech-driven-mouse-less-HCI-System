# Enhanced Vision and Speech-Driven Mouse-Less HCI System — Showcase Website

This folder contains a static, responsive project showcase website built with pure HTML, CSS, and JavaScript. It requires **no backend, no database, no Node.js/npm, and no build step**, and will **not** overwrite your existing Python files.

> **Accuracy Note:** This website is a portfolio showcase only. The actual Python application requires local webcam, microphone, and operating-system access.

## Included Files
- `index.html` — Main showcase webpage
- `style.css` — Modern dark-theme styling with cyan/violet accents
- `script.js` — Mobile navigation and smooth scroll-reveal interactions
- `assets/workflow.svg` — Vector architecture & dual-input pipeline diagram
- `README.md` — These deployment instructions

## How to Deploy on GitHub Pages
1. Extract the ZIP archive.
2. Upload `index.html`, `style.css`, `script.js`, and the `assets/` folder into the **root** of your existing GitHub repository:
   `https://github.com/sangeereddy30/Enhanced-Vision-and-speech-driven-mouse-less-HCI-System`
   *(Tip: Rename or keep your existing `README.md` so you don't accidentally overwrite your project's Python README.)*
3. Commit the changes.
4. Open **Settings → Pages** in your GitHub repository.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Choose **`main`** and **`/(root)`**.
7. Click **Save** and wait a minute or two for deployment.

Your live site will be available at:
`https://sangeereddy30.github.io/Enhanced-Vision-and-speech-driven-mouse-less-HCI-System/`

## Adding Your Demo Video Later
Open `index.html`, locate the `#demo` section, and replace the `.demo-placeholder` contents with either:
- An HTML `<video>` tag pointing to `assets/your-demo.mp4`, or
- A YouTube `<iframe>` embed code.
