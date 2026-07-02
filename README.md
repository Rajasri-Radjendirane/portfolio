# Rajasri Radjendirane — Portfolio

A single-page personal portfolio built with plain HTML, CSS, and JavaScript.

## Files
- `index.html` — page structure/content
- `style.css` — all styling
- `script.js` — mobile menu + contact form behavior

## Before you push: things to personalize
- Replace the `#` in the **Live Demo** / **GitHub Repo** links (Projects section) with real links.
- Replace the `#` in the **LinkedIn** / **GitHub** links (Contact section) with your real profile URLs.
- Replace the "RR" avatar box with a real photo if you'd like (see instructions below).
- Add more `<div class="project-card">` blocks as you build more projects.

### To add a real photo instead of the "RR" initials box
In `index.html`, replace:
```html
<div class="avatar-box">RR</div>
```
with:
```html
<img src="your-photo.jpg" alt="Rajasri Radjendirane" class="avatar-box" style="object-fit:cover;">
```
Then place `your-photo.jpg` in the same project folder.

---

## 1. Run it locally in VS Code

1. Open VS Code.
2. `File > Open Folder` → select the `portfolio` folder (the one with `index.html`, `style.css`, `script.js`).
3. Install the **Live Server** extension (Extensions icon on the left sidebar → search "Live Server" by Ritwick Dey → Install).
4. Right-click `index.html` in the file explorer → **Open with Live Server**.
5. Your browser opens automatically at something like `http://127.0.0.1:5500/index.html` and reloads live as you edit and save files.

That's it — no build tools, no npm install needed.

## 2. Push it to GitHub

### First time setup (if you don't have Git installed)
- Install Git from https://git-scm.com/downloads
- Create a free GitHub account at https://github.com if you don't have one

### Push the project
Open a terminal in VS Code (`Terminal > New Terminal`) inside the `portfolio` folder, then run:

```bash
git init
git add .
git commit -m "Initial commit: personal portfolio"
```

Now go to https://github.com/new and create a new repository:
- Name it something like `portfolio` or `my-portfolio`
- Keep it **Public**
- Do NOT initialize with a README (you already have one)
- Click **Create repository**

GitHub will show you a page with commands. Copy the ones under **"…or push an existing repository from the command line"**, they'll look like this:

```bash
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
git branch -M main
git push -u origin main
```

Run those in your terminal. If asked, sign in to GitHub in the browser window that pops up.

Refresh your GitHub repo page — your files should now be there.

## 3. Make it live (free) with GitHub Pages

1. On your GitHub repo page, go to **Settings** (top tab).
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment > Source**, select **Deploy from a branch**.
4. Under **Branch**, select `main` and folder `/ (root)`, then click **Save**.
5. Wait 1-2 minutes, then refresh the page — you'll see a green box with your live URL, something like:
   `https://YOUR-USERNAME.github.io/portfolio/`

That link is now your live portfolio. Share it on your resume, LinkedIn, and job applications.

## 4. Making future edits

Whenever you update your portfolio (add a new project, fix text, etc.):

```bash
git add .
git commit -m "Describe what you changed"
git push
```

GitHub Pages auto-updates your live site within a minute or two of each push.

## 5. Making the contact form actually send you emails (optional)

Right now the contact form just shows a "thanks" message but doesn't send anything anywhere. To make it functional without needing a backend server, you can use a free service like **Formspree** (https://formspree.io):

1. Sign up free at formspree.io and create a new form — it gives you an endpoint URL.
2. In `index.html`, change:
   ```html
   <form class="contact-form" id="contactForm">
   ```
   to:
   ```html
   <form class="contact-form" id="contactForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
3. Remove or adjust the JS `preventDefault()` block in `script.js` if you want a normal page redirect on submit, or keep it and use Formspree's AJAX integration (their docs show the exact JS snippet).

This is optional — the portfolio works perfectly fine without it.
