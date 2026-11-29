# Ahmed Amine Ouqlani — Engineering Portfolio

Personal portfolio of Ahmed Amine Ouqlani, first-year engineering student at ENSEEIHT (Toulouse INP), specializing in Electrical Engineering, Energy and Automatic Control (3EA).

Live site: https://amine-ouqlani.github.io

## Structure

- `index.html` — the whole site, in 6 tabs: Welcome, Engineering Courses (projects), Civic Engagement, Mobility, Careers, Sports & Interests. Each tab can be linked directly: `#welcome`, `#courses`, `#civic`, `#mobility`, `#careers`, `#interests`
- Parts still to write are outlined in dashed yellow with a "To complete" tag (`class="placeholder"` in the HTML)
- `assets/videos/elevator-pitch.mp4` — the elevator pitch video shown in the Careers tab (or embed a YouTube video instead; see the comment in `index.html`)
- `assets/css/style.css`, `assets/js/script.js` — styles and behaviour
- `assets/images/` — photos and project images
- `assets/docs/` — PDFs linked from the site (TIPE presentation, revision books, CV)
- `assets/docs/cv-source/` — LaTeX source of both CVs (`cvstyle.tex` is the shared layout). Rebuild with `pdflatex Ahmed-Amine-Ouqlani-CV-EN.tex` and `pdflatex Ahmed-Amine-Ouqlani-CV.tex`, then copy the PDFs into `assets/docs/`

## Credits

Built from the open-source [vCard personal portfolio](https://github.com/codewithsadee/vcard-personal-portfolio) template by codewithsadee, released under the MIT License (see `LICENSE`).
