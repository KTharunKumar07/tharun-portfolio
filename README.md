# K Tharun Kumar - Portfolio (HTML + CSS + Bootstrap 5, no JavaScript)

```
portfolio-html/
  index.html
  css/style.css
  images/profile.jpg   <- replace with your photo (keep the name)
  README.md
```
## View it
Double-click `index.html`. Needs internet once, because Bootstrap, icons and fonts load from a CDN.

## Edit
Search `index.html` for `EDIT`: project details and links, Education rows, and your email in the form (`mailto:`). Colours are variables at the top of `css/style.css`.

## Notes
- Theme toggle (top right) uses a hidden checkbox + CSS `:has()`. It does not remember your choice after a reload (that needs JavaScript).
- The contact form opens the visitor's email app; it does not send by itself.
- Scroll progress line and fade-in on scroll work in Chrome/Edge; other browsers show everything normally.

## GitHub Pages
```bash
git init && git add . && git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/KTharunKumar07/tharun-kumar-portfolio.git
git push -u origin main
```
Then repo > Settings > Pages > Deploy from branch > main / (root). Live link: `https://ktharunkumar07.github.io/tharun-kumar-portfolio/`
