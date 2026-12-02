# Fever Films

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Playwright](https://img.shields.io/badge/tested%20with-Playwright-2EAD33)
[![Live](https://img.shields.io/badge/Live-GitHub%20Pages-D4A017)](https://gupta1705.github.io/fever-films/)

The website for **Fever Films**, the advertising arm of The Viral Fever (TVF). One dark, cinema-style page: a
full-bleed showreel opens the site, the logo docks into the nav as you scroll, and the Work section rolls through
each brand (CyberDost, Aamir Khan Productions, Spotify, UltraTech and more) in its own colour, with films playing in
place and a lightbox viewer. Directors' portraits and an always-visible "Email a brief" button close it out.

![Fever Films homepage](docs/screenshot.png)

## Built with
- Plain HTML, CSS and JavaScript: no framework, no build step (`index.html`, `style.css`, `app.js`)
- Video montage cut with FFmpeg (`scripts/make-montage.sh`)
- A Playwright smoke test (`tests/smoke.cjs`) that checks assets resolve, the opening hands over to the montage,
  films open in the viewer, faces are never framed under the logo, and nothing overflows on a phone

## Run locally
```bash
python -m http.server 8765
# then open http://localhost:8765
```

Smoke test (needs Playwright installed globally):
```bash
NODE_PATH="$(npm root -g)" node tests/smoke.cjs            # local
BASE=https://gupta1705.github.io/fever-films node tests/smoke.cjs   # live site
```

Design history: [`docs/iteration-3.md`](docs/iteration-3.md).

---

<sub>Built for The Viral Fever (TVF). Code shared with permission; all rights reserved by TVF.</sub>
