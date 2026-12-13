# CanadianSoftwareDev - Project Analysis

## Repository Overview
- **GitHub**: xenyal/xenyal.github.io
- **Live Site**: https://canadiansoftwaredev.com/
- **Last Active**: December 2019 (approximately 12 years ago)
- **Production Branch**: `master` (GitHub Pages default)
- **Additional Branch**: `gh-pages`

## Technology Stack
- **Frontend**: Static HTML/CSS/JavaScript
- **No Build System**: Direct deployment from repository
- **Dependencies**: 
  - jQuery (bundled: `javascripts/lib/dep/jquery.min.js`)
  - jQuery fullPage.js (bundled: `javascripts/lib/dep/jquery.fullPage.min.js`)
  - Stats.js for FPS monitoring (bundled)
  - Google Fonts (external: Playfair Display, Lato)
  - Font Awesome (bundled: `stylesheets/fontawesome.css`)

## Site Structure
- **index.html**: Main landing page with full-page sections
  - Intro section with animated canvas background
  - About section (currently empty)
  - Experience section (currently empty)
  - Employment section (currently empty)
  - Contact section (currently empty)
- **404.html**: Custom 404 error page
- **resume.pdf**: Downloadable resume
- **CNAME**: Custom domain configuration (`canadiansoftwaredev.com`)

## JavaScript Features
- **Animated Canvas Background**: Particle/universe animation in intro section
  - Creates starfield/comet effect
  - Uses HTML5 Canvas API
  - FPS monitoring via Stats.js
  - Responsive to window resize
- **Legacy Code**: Commented-out fullPage.js initialization (lines 37-44 in index.html)

## CSS
- **main.css**: Primary stylesheet with layout and animations
- **normalize.css**: CSS normalization
- **reset.css**: CSS reset (commented out in HTML)
- **fontawesome.css**: Icon font
- **jquery.fullPage.css**: Full-page scrolling plugin styles

## Local Development
```bash
# Serve locally
python -m http.server 8080 --bind 127.0.0.1

# View at http://127.0.0.1:8080
```

## Deployment
- **Method**: GitHub Pages (automatic from `master` branch)
- **Custom Domain**: canadiansoftwaredev.com (via CNAME file)
- **No CI/CD**: Direct push to master triggers deployment

## Known Issues / Areas for Improvement
1. **Empty Sections**: About, Experience, Employment, and Contact sections are empty
2. **Legacy Dependencies**: jQuery and plugins are outdated
3. **No Package Manager**: No package.json or dependency management
4. **Google Analytics**: Uses old UA tracking (should migrate to GA4)
5. **No Build Process**: No minification or optimization
6. **Commented Code**: Several commented-out sections in HTML

## Next Steps for Maintenance
1. Review and update content in empty sections
2. Consider modernizing dependencies (React, Vue, or vanilla JS)
3. Add build process (Vite, Webpack, or simple minification)
4. Update analytics to GA4
5. Add proper meta tags for SEO
6. Consider adding blog or portfolio section

## SSH Configuration Note
Due to agent shell sandboxing, SSH commands require explicit key path:
```bash
ssh -i /c/Users/Vincent/.ssh/github_ed25519 -T git@github.com
```

For git operations:
```bash
GIT_SSH_COMMAND="ssh -i /c/Users/Vincent/.ssh/github_ed25519" git pull
GIT_SSH_COMMAND="ssh -i /c/Users/Vincent/.ssh/github_ed25519" git push
```
