<h1 align="center">Portfolio (2025 to 2026)</h1>

<p align="center">My previous portfolio, kept for reference.<br>
<strong><a href="https://www.altaxia.fr/projets/">The current one is on altaxia.fr</a></strong></p>

A single-page site in French and English that shows each project inside its own small 3D scene: a galaxy to travel through, an isometric meadow, a dungeon where you can fight.

## How it is made

- [Vite](https://vite.dev) and plain JavaScript modules, with no framework
- [three.js](https://threejs.org) for the scenes, with Draco-compressed models
- A small router and a translation file, both written for the site

| File | Role |
|---|---|
| `src/hero-liquid.js` | Liquid effect of the home page |
| `src/galaxy-scene.js` | Galaxy |
| `src/iso-scene.js` | Playable isometric meadow |
| `src/dungeon-scene.js` | Playable dungeon |
| `src/project-scene.js` | 3D scene of a project page |
| `src/router.js`, `src/i18n.js` | Navigation and languages |

## Run it

```bash
npm install
npm run dev
```

## Rights

Design and code: Léïa Percherancier. No open source licence: you are welcome to read the code, please ask before reusing it.
