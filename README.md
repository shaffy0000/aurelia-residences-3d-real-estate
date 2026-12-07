# Aurelia Residences — Scroll-Driven Luxury Real-Estate Website

**A cinematic, scroll-controlled "fly-through" website for a 50-storey tower on Dubai Marina — rise up the façade and glide through the top three floors as you scroll.**

> 🔒 **Source code is private.** This repository is a showcase of the project.

![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-88CE02?logo=greensock&logoColor=black)
![Lenis](https://img.shields.io/badge/Lenis-smooth%20scroll-111111)
![WebGL](https://img.shields.io/badge/WebGL-custom%20shader-990000?logo=webgl&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20modules-F7DF1E?logo=javascript&logoColor=black)
![Playwright](https://img.shields.io/badge/Playwright-automated%20QA-2EAD33?logo=playwright&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-image%20sequences-007808?logo=ffmpeg&logoColor=white)

![Aurelia Residences — scroll journey (design v2)](screenshots/v2-scroll-journey.gif)

## Overview

Aurelia Residences is a concept marketing website for a fictional ultra-luxury residential tower in Dubai Marina. Instead of a static hero image, the whole first half of the page is a **scroll-scrubbed film**: the camera starts at the foot of the tower at blue hour, rises up the façade, pushes through the glass into a three-bedroom residence on floor 48, continues up to the sky-amenities floor (49) and ends in the penthouse and rooftop on floor 50. Each floor gets an overlay with its specs and price, and a floor gauge tracks where the "camera" is.

After the journey the site continues with classic sales sections — the tower in numbers, amenities, location with drive times, payment plan, an enquiry form and a downloadable brochure.

The project was built in **two design versions** that share the same journey engine:

| | Version 1 — *Classic* | Version 2 — *Editorial* |
| --- | --- | --- |
| Typography | Cormorant Garamond + Manrope | Instrument Serif + Hanken Grotesk (+ Cormorant/Manrope) |
| Rendering | 2D canvas with cross-dissolves | WebGL fragment shader (2D canvas fallback) |
| Effects | Smooth frame blending | Radial motion blur through the glass, warm light bloom, vignette, animated film grain, pointer parallax |
| Look | Boxed floor indicator, square buttons | Framed viewport, "LEVEL" gauge, pill buttons, italic accents, coordinates |

## Key features

- **Scroll-scrubbed image-sequence journey** — six scenes (exterior → floor 48 → transition → floor 49 → transition → floor 50), around 960 frames per device variant at 24 fps, separately encoded for desktop (16:9) and mobile (9:16 crop).
- **Smart frame streaming** (`SequenceStore`) — frames are fetched as compressed WebP blobs nearest to the current position first, only for the current and next scene, and only a small window is decoded to `ImageBitmap` off the main thread — keeping scrubbing smooth and memory bounded.
- **Eased virtual camera** — ScrollTrigger reports journey progress; each tick the camera eases towards it and the right frame (or blend of frames and scenes) is drawn.
- **WebGL compositor (v2)** — one fragment shader blends the current frame, the next frame and the next scene's first frame, adding push-through motion blur, bloom at the moment of crossing, vignette, film grain and subtle pointer parallax. Falls back to a 2D renderer if WebGL is unavailable.
- **Floor overlays & gauge** — per-floor title, specs (interior area, bedrooms, bathrooms, outlook) and starting price, plus a live floor gauge (G → 50).
- **Sales sections** — tower facts, amenities gallery and list, location radar with drive times, construction-linked payment plan, enquiry form with client-side validation (name, phone with country code, email, residence of interest) and success state, PDF brochure download, floating WhatsApp button.
- **Config-driven content** — all scenes, floors, copy and figures live in a single `site.config.js`.
- **Accessible & resilient** — `prefers-reduced-motion` gets a static version of the journey; loader waits only for the frames needed for the opening scene.
- **Asset pipeline** — `build-sequences.mjs` turns rendered video clips into WebP image sequences and a manifest using FFmpeg.
- **Automated QA** — a Playwright script (`verify.mjs`) loads the site on desktop (1440×900) and mobile (390×844), scrolls the whole journey down and up while sampling frames (blank frames, backwards steps, jumps, console errors, failed requests), records scroll videos, captures screenshots of every section and tests the form's error and success states and the reduced-motion version.

## Tech stack

| Area | Tools |
| --- | --- |
| Front end | Vanilla JavaScript (ES modules), HTML, CSS, Vite |
| Motion | GSAP ScrollTrigger, Lenis smooth scroll |
| Rendering | Canvas 2D, WebGL (custom GLSL shader), `createImageBitmap` |
| Fonts | Fontsource (Cormorant Garamond, Manrope, Instrument Serif, Hanken Grotesk) |
| Tooling | FFmpeg / ffprobe (sequence builder), Playwright (end-to-end verification) |

## Screenshots

### Version 1 — Classic

![v1 hero](screenshots/v1-01-hero.jpg)

| | |
| --- | --- |
| ![v1 floor 48](screenshots/v1-02-floor-48.jpg) | ![v1 floor 50](screenshots/v1-03-floor-50-penthouse.jpg) |
| **Floor 48** — three-bedroom residence overlay | **Floor 50** — penthouse and rooftop |
| ![v1 amenities](screenshots/v1-04-amenities.jpg) | ![v1 location](screenshots/v1-05-location.jpg) |
| **Amenities** — private club on the 49th floor | **Location** — drive-time radar and list |

### Version 2 — Editorial

![v2 hero](screenshots/v2-01-hero.jpg)

| | |
| --- | --- |
| ![v2 floor 49](screenshots/v2-02-floor-49-sky-amenities.jpg) | ![v2 floor 50](screenshots/v2-03-floor-50-penthouse.jpg) |
| **Floor 49** — sky amenities | **Floor 50** — penthouse and rooftop |
| ![v2 the tower](screenshots/v2-04-the-tower.jpg) | ![v2 payment plan](screenshots/v2-05-payment-plan.jpg) |
| **The tower** — key figures | **Payment plan** — 20 / 40 / 40 |

### Mobile

<p align="center">
  <img src="screenshots/v1-mobile-hero.jpg" alt="v1 mobile hero" width="240" />
  &nbsp;
  <img src="screenshots/v2-mobile-hero.jpg" alt="v2 mobile hero" width="240" />
  &nbsp;
  <img src="screenshots/v2-mobile-floor-48.jpg" alt="v2 mobile floor 48" width="240" />
  <br /><em>v1 hero · v2 hero · v2 floor 48 (390 × 844, dedicated 9:16 sequences)</em>
</p>

## How it works

1. **Content** — `site.config.js` defines the scenes (with how much scroll each one takes), floors, copy and figures.
2. **Assets** — rendered clips are converted by `build-sequences.mjs` into per-scene WebP frames for desktop and mobile, plus `manifest.json`.
3. **Timeline** — `timeline.js` maps total scroll length to scenes; `journey.js` connects ScrollTrigger progress to an eased camera position and tells the overlays and gauge where the camera is.
4. **Rendering** — `SequenceStore` streams and decodes frames on demand; the renderer (2D in v1, WebGL in v2) draws the current frame and blends neighbouring frames and scenes.
5. **Verification** — `verify.mjs` runs the full end-to-end check in Playwright on desktop and mobile; the latest v2 run passed on desktop, mobile and reduced motion with zero blank frames, backward steps, console errors or failed requests.

## Status

✅ Complete concept build — both versions built for production. Aurelia Residences is a **fictional project**: all visuals are AI-generated and every figure (prices, sizes, dates, contact details) is sample data, as stated in the site's own footer.
