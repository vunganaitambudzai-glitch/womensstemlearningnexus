# Women’s STEM Learning Nexus

A static website sharing free online STEM courses, digital skills training, and learning resources for women and girls.

The supplied website uses HTML, CSS, and browser JavaScript, with local images and Google Fonts. Its original files were preserved without changes.

## Local preview

Serve the `public` directory with any static HTTP server, such as `python3 -m http.server 8000 --directory public`, then open `http://localhost:8000`.

Netlify publishes `public` directly using `netlify.toml`. No installation or build step is required.

## Updates
- Removed the intro paragraph under "Explore Free Online STEM Courses".
- Added Google Analytics 4 (set `GA_MEASUREMENT_ID` in `index.html`) with course and platform click events.
- Added robots meta, JSON-LD structured data and sitemap lastmod. See `SETUP-GUIDE.md`.
- Added 4 courses: IBM SkillsBuild Cybersecurity and Data Analytics certificates (University of the People), and WorldQuant University MSc in Financial Engineering and MSc in Strategic AI and Innovation.
