# Web 3D Assignment — Interactive 3D Product Showcase

Final-year university web 3D assignment by **Gary Hung** (University of Sussex, 2023): an interactive website showcasing 3D models of Coca-Cola, Sprite and Dr Pepper cans, with a PHP/Laravel backend serving site content.

> Originally hosted at `users.sussex.ac.uk/~kh503/3dapp/assignment/gary_app_h5/index.html` during the assignment; that university hosting may no longer be live.

## What it does

- Interactive 3D can models (glTF) with textures, wireframe/line renders and animations in the browser
- Pages for home, models, about and contact, plus an image gallery
- VR/WebXR support in the original submission (viewable with a WebXR-capable browser/plugin)
- Laravel backend API returning site information (about/contact content) as JSON from a SQLite database

## Tech & skills shown

- **Front end:** HTML, CSS (Bootstrap, custom styles), JavaScript, jQuery, Swiper, Fancybox
- **3D:** glTF models and textures, Blender source file, Three.js/WebGL-style model loading, HDR environment
- **Back end:** PHP 8, Laravel, Composer, SQLite (PDO), API routes and migrations
- **Workflow:** separating front end, back end and model assets; documenting setup

## Project structure

```
├── gary_app_h5/        # Front-end site: pages, CSS/JS, glTF models, textures, gallery
├── gary_app_server/    # Laravel backend: API routes, models, migrations, SQLite
├── models/             # Standalone 3D models (Coca-Cola, Sprite, Dr Pepper + wire renders)
└── images/             # Screenshots used in documentation
```

## How to run

**Front end:** serve the `gary_app_h5/` folder with any static web server and open `index.html` (opening files directly may block model loading):

```bash
cd gary_app_h5
python -m http.server 8000
# then visit http://localhost:8000
```

**Back end:** requires PHP 8+, Composer, and the `pdo_sqlite` extension enabled in `php.ini`:

```bash
cd gary_app_server
composer install
php artisan migrate
php artisan serve
```

## What I learned

How 3D assets move from modelling software into a real web page — export formats (glTF), textures, file size and loading behaviour — and how a small Laravel API can feed content to a front end. It also taught me to check what I commit: this repository is preserved as submitted, including student-era setup files.

## Context

University of Sussex final-year assignment, submitted May 2023, as part of my BSc (Hons) Games and Multimedia Environments (2:1). Brand names and can designs belong to their respective owners and are used here for coursework only. See my [profile](https://github.com/GayRy) for my other projects.
