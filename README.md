# Creative Studio - PSD to HTML

A one-page website template for a creative studio.
It was made from a PSD design using HTML, CSS and Bootstrap 3.

## Background

- This was made in 2017 in the LEDP program.
- **This is only for front-end practice. It is not a professional project.**

## Page sections

- Header with mail link, logo and menu
- Banner image with a big heading
- About, Benefits and Testimonials in three columns
- Portfolio grid with 4 images and a hover effect
- Blog updates and social icons
- Footer with links, copyright and logo

Elements animate in as you scroll (WOW.js and animate.css).

## Tech stack

All libraries are saved in the repo. There is no build step and no package manager.

- HTML5 and CSS3
- Bootstrap 3.3.7
- jQuery 3.2.1
- Font Awesome 4.7.0
- animate.css 3.5.2
- WOW.js 1.1.3
- Custom code: `css/style.css` and `js/my.js`

## Project structure

```
.
├── index.html    # the only page
├── css/          # bootstrap, font-awesome, animate, style
├── js/           # jquery, bootstrap, wow, my.js
├── fonts/        # Font Awesome fonts
├── images/       # page images
└── docs/         # project docs and tasks
```

## Getting started

You do not need to install or build anything.

1. Download or clone this repo.
2. Open `index.html` in your browser.

Or run a small local server in the project folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Known issues

- Menu and footer links point to section ids that do not exist.
- There is no mobile menu. The menu is hidden on small screens.
- Some buttons and icons look clickable but are not links.
- jQuery and Bootstrap are old versions and should be updated.

See the full list in [docs/tasks/index.md](docs/tasks/index.md).

## AI / Agent docs

- [AGENTS.md](AGENTS.md) - rules and quick guide for AI assistants
- [docs/index.md](docs/index.md) - project documentation

## License

This repo has no LICENSE file, so no license is given for the custom code.
The included libraries keep their own licenses, as written in their file headers.
