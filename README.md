# Prabhakar J — Developer Portfolio

Source code for my personal developer portfolio, showcasing projects in AI-enabled applications, real-time systems, IoT and data analytics.

**Live portfolio:** https://prabhakar-j-portfolio.vercel.app  
**Canonical source repository:** https://github.com/light337-hub/Prabhakar-j--portfolio  
**LinkedIn:** https://www.linkedin.com/in/sk-prabhakar/

## Featured work

- **AURA** — AI-powered project management and business intelligence platform. [Repository](https://github.com/light337-hub/project-AURA)
- **BIDNEX** — Real-time technical competition platform. [Repository](https://github.com/light337-hub/BIDNEX-V2)
- **AIS Vessel Tracking** — AIS NMEA decoding, serial communication, WebSocket streaming and a live Leaflet map. Developed as an internship team project.
- **Power BI Dashboard** — Student/course data visualization. [Repository](https://github.com/light337-hub/power-bi)
- **Gemini Starfighter** — Browser-based interactive game prototype. [Repository](https://github.com/light337-hub/Project-x)

## Technology

React · Vite · JavaScript · Three.js · React Three Fiber · Drei · Framer Motion · Python · Flask · Node.js · Express · Socket.IO · Power BI · Pandas · NumPy · Leaflet · WebSockets

## Local setup

**Prerequisites:** Node.js and npm.

```bash
git clone https://github.com/light337-hub/Prabhakar-j--portfolio.git
cd Prabhakar-j--portfolio
npm install
npm run dev
```

Create a production build:

```bash
npm run build
npm run preview
```

## Repository structure

- `src/components/sections/` — portfolio page sections
- `src/components/aura/` — AURA case-study sections
- `src/pages/` — home, AURA and not-found routes
- `src/three/` — managed 3D scene, stations and shader code
- `src/data/` — portfolio and project content
- `public/` — portrait, certificate originals, resume and visual assets
- `tools/earth/` — deterministic Earth texture-generation tools and test harness

## 3D scene notes

The portfolio uses a shared 3D scene with a reduced-motion/static fallback. Earth textures are stylized procedural approximations; they are not satellite imagery or survey-grade geographic data. Certificate originals and the resume are retained as supplied.

## Project status

This repository contains an evolving portfolio implementation. The build and browser behavior should be verified after dependency installation before deployment. Visual refinements from the alternate portfolio source are being consolidated through a reviewable pull request; that other repository remains available as a rollback copy until the new deployment is verified.

## Contact

- Portfolio: https://prabhakar-j-portfolio.vercel.app
- LinkedIn: https://www.linkedin.com/in/sk-prabhakar/
- GitHub: https://github.com/light337-hub
