# Anastasia Kharina | Resume Website

A modern, responsive resume website built with plain HTML and CSS, ready to host on GitHub Pages.

## 🌐 Live Preview

To preview the website locally:

```bash
# Navigate to the directory
cd resume-website

# Using Python 3
python3 -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000
```

Then open `http://localhost:8000` in your browser.

## 🚀 Deploy to GitHub Pages

### Option 1: GitHub Pages (New Files Flow)

1. **Create a new GitHub repository** (or use an existing one)
   - Name it something like `resume` or `portfolio`
   - Make it public

2. **Push your files**
   ```bash
   cd resume-website
     git init
     git add .
     git commit -m "Initial commit - Resume website"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click Settings → Pages (in left sidebar)
   - Under Build and deployment → Source, select "Deploy from a branch"
   - Select `main` branch and `/ (root)` folder
   - Click Save

4. **Access your site**
   - Wait 1-2 minutes for deployment
   - Visit `https://YOUR_USERNAME.github.io/YOUR_REPO`

### Option 2: GitHub Pages (User/Organization Site)

For a personal site at `https://YOUR_USERNAME.github.io/`:

1. Create a repository named `YOUR_USERNAME.github.io`
2. Push your files to it
3. Enable GitHub Pages as above
4. Your site will be at `https://YOUR_USERNAME.github.io/`

## 📝 Customization

### Update Content
- Edit `index.html` to change your resume content
- Update contact information, experience, education, etc.

### Change Colors
- Edit `styles.css` and modify the CSS variables in the `:root` selector at the top:
  ```css
  :root {
      --primary-color: #2563eb;    /* Main blue color */
      --secondary-color: #1e40af;  /* Darker blue */
      --accent-color: #3b82f6;     /* Light blue accent */
      ...
  }
  ```

### Add Social Links
- In `index.html`, update the contact links in the header:
  ```html
  <a href="mailto:your@email.com" class="contact-link">✉️ your@email.com</a>
  <a href="https://linkedin.com/in/YOUR_PROFILE" target="_blank" class="contact-link">💼 LinkedIn</a>
  ```

## 🎨 Features

- ✅ Fully responsive design (mobile, tablet, desktop)
- ✅ Clean, professional layout
- ✅ Print-friendly styles
- ✅ Fast loading (no frameworks or dependencies)
- ✅ Modern gradient design
- ✅ Semantic HTML structure
- ✅ Accessibility friendly

## 📱 Browser Support

Works on all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

## 📄 Print

The website is print-friendly! Press `Ctrl/Cmd + P` to print or save as PDF.

---

Built with ❤️ for Anastasia Kharina
