# Raiden Aponesto — Personal Portfolio

A one-page responsive portfolio built with HTML and Tailwind CSS via the required CDN, plus a small custom stylesheet.

## Folder structure
- `index.html` — portfolio page
- `css/style.css` — custom styles and responsive layout
- `images/` — profile photo and video poster
- `videos/` — 30-second introduction video

## Before submitting
1. Replace the profile placeholder with a clear professional photo. In `index.html`, change `images/profile-placeholder.svg` to `images/profile.jpg`.
2. Add your 30-second MP4 as `videos/intro.mp4`.
3. Replace `YOUR-EMAIL@example.com` in `index.html` with your real email.
4. Replace the GitHub and LinkedIn links with your actual profile URLs (or remove LinkedIn if you do not use it).
5. Review each project description and add real project screenshots if available.
6. Test on desktop and phone.

## Run locally
Open this folder in VS Code and use the Live Server extension, or open `index.html` in a browser.

## GitHub
Create a repository named `aponesto-final-project`. In the VS Code terminal, run:

```bash
git init
git add .
git commit -m "Create personal portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/aponesto-final-project.git
git push -u origin main
```
Replace the repository URL with your actual GitHub repository URL.

## Vercel
1. Sign in to Vercel using GitHub.
2. Choose **Add New → Project**.
3. Import `aponesto-final-project`.
4. Keep the framework preset as **Other**; leave build command and output directory empty/default.
5. Click **Deploy**.

The site is a static HTML project and does not require a build step.
