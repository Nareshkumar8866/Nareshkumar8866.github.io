PROJECTS PAGE: how to use
=========================
1. Copy these into the SAME folder as your existing index.html:
     projects.html
     projects-data.js
     images/projects/   (6 screenshots already inside)
   Nothing existing is overwritten or deleted. Link to it with: <a href="projects.html">Projects</a>

2. Add screenshots: save each image into images/projects/ using the file name
   written in projects-data.js (e.g. alakh-realty.webp).
   Best size 1600x1000 (16:10), .webp or .jpg, under 300 KB.
   Missing image = a branded placeholder with the project initials.

3. Edit projects-data.js to change names, categories, descriptions or URLs.
   Projects with url "" show no link. Add the URL and the card becomes clickable.

Behaviour
- Desktop (mouse, 1025px+): pinned horizontal 3D scroll, image parallax, card tilt,
  custom curved cursor with VIEW PROJECT.
- Tablet: 2-column grid, simple fade-in.
- Mobile: normal vertical list, default cursor.
- "Reduce motion" setting: everything stays static.
Needs internet for GSAP (cdnjs) and Google Fonts.
