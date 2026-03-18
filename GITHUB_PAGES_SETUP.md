# GitHub Pages Configuration for PSX Ebook

This repository is configured for GitHub Pages deployment.

## Files Added:

1. **README.md** - Repository description and documentation
2. **.github/workflows/deploy.yml** - Automated deployment workflow
3. **docs/index.html** - Beautiful landing page
4. **.gitignore** - Standard git ignore rules

## Setup Instructions:

### 1. Initialize Git Repository (if not done)
```bash
git init
git add .
git commit -m "Initial commit: Setup for GitHub Pages"
```

### 2. Create GitHub Repository
- Go to https://github.com/new
- Create a new repository (name it `ebook` or similar)
- Copy the repository URL

### 3. Push to GitHub
```bash
git remote add origin <your-repo-url>
git branch -M main
git push -u origin main
```

### 4. Enable GitHub Pages
- Go to your repository on GitHub
- Click **Settings** → **Pages**
- Under "Source", select **GitHub Actions**
- Click **Save**

### 5. View Your Ebook
Your ebook will be published at:
```
https://<your-username>.github.io/<your-repo-name>/
```

## Important Notes:

- Replace links in `README.md` and `docs/index.html` with your actual GitHub URLs
- Keep your PDF at `/docs/PSX-Ebook.pdf`
- The workflow automatically deploys when you push to main branch

## GitHub Pages Link Template:
Once deployed, your GitHub Pages URL will be:
```
https://<your-username>.github.io/<repo-name>/
```

And your repository URL will be:
```
https://github.com/<your-username>/<repo-name>
```
