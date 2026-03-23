# ~/blog

A personal blog with a retro terminal aesthetic. Static HTML, no build tools, no dependencies.

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g., `my-blog` or `username.github.io`)
2. Push this folder to the repo:

```bash
cd blog
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

3. Go to **Settings → Pages** in your repo
4. Under "Source", select **Deploy from a branch**
5. Choose `main` branch, `/ (root)` folder → Save
6. Your blog will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO/`

> If you name your repo `YOUR_USERNAME.github.io`, it lives at `https://YOUR_USERNAME.github.io/`

## Writing a new post

1. Copy `posts/hello-world.html` → `posts/your-new-post.html`
2. Edit the title, date, tags, and body content
3. Add a new `<article class="post-entry">` block in `index.html` (put newest at the top)
4. Commit and push

That's it. No build step. No static site generator. Just HTML.

## Structure

```
blog/
├── index.html              ← homepage with post list
├── about.html              ← about page (make it yours)
├── posts/
│   └── hello-world.html    ← your first post (use as template)
└── README.md
```

## Customise

- **Your name / title**: Edit the `<h1>` in `index.html`
- **Tagline**: Edit the `site-tagline` line
- **Colors**: Change CSS variables in `:root` (try `--phosphor: #ffaa00` for amber)
- **Font**: Swap `IBM Plex Mono` for any monospace font you like
- **About page**: Rewrite `about.html` entirely — it's yours

## Philosophy

No JavaScript. No tracking. No analytics. No cookies. No AI.
Just words.
