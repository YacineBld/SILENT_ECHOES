# SILENT ECHOES — Digital Humanity

> *We live through screens. What does that do to us?*

**Silent Echoes** is an interactive, single-page web documentary created by a team including myself, Anouar SEIF EDDINE MEZIANI and Liza Hachmaoui— about the hidden human cost of our digital lives. It follows the "echoes" our clicks leave behind — in our brains, in our classrooms, in war zones, and in the rivers that cool the machines.

The project is not anti-technology. Its question is not *whether* we use technology, but whether **we** use it — or it uses us.

🔗 **Live site:** https://yacinebld.github.io/SILENT_ECHOES/

---

## The journey

The site is structured as a descent through five chapters, framed by an introduction and a live news section.

| Section | Theme | What you'll find |
|---|---|---|
| **The Signal** (intro) | Our life through screens | Animated key statistics (screen time, internet users, cyberbullying, data-centre water use) and *"A day, as the algorithm sees it"* — click through an ordinary day and watch an advertising profile being built about you. |
| **01 — The Attention Economy** | How platforms capture our attention | *Echo*, a "mirror companion" that reflects your habits back at you, a **Focus Test** against a stream of distractions, and *The Social Dilemma* trailer. |
| **02 — Silent Echoes** | Cyberbullying and the bystander effect | An **interactive group-chat story**: Maya shares her artwork, the chat turns cruel — and you choose what to do. Each choice leads to a different ending. Followed by *Report or Scroll?* and the short film *Create No Hate*. |
| **03 — Silent Intelligence** | AI in modern warfare | *The 20-Second Decision* — a role-play on algorithmic targeting inspired by the +972 *Lavender* investigation — and *Spot the Bot*, on AI-generated content. |
| **04 — The Hidden Cost** | The environmental footprint of the digital world | *The Thirst Calculator*, estimating the water behind your online habits, and a DW report on data centres. |
| **05 — Reconnect** | Solutions | Six practical habits, a five-question **diagnostic quiz**, and **The Digital Pledge** — pick your commitments, sign, and screenshot your card. |
| **Watch** | The evidence | A video library of short films, documentaries and talks, sorted by theme. |
| **This is happening — Now** | Live feed | Real headlines pulled live from BBC and The Guardian RSS feeds, filtered by topic, with curated fallback links. |
| **Sources & Credits** | — | Every statistic and video is referenced. |

The hero section holds our two original films. Both stay **locked until our class presentation** so nothing is spoiled: **version 1** of the short film (*"Silent Echoes — Digital Humanity"*) shows a "CLASSIFIED" card, and the full film shows a "SOON" card.

## 🎬 New: *Silent Echoes* — the full film (coming soon)

The project now includes a full animated short film. It sits right under version 1 at the top of the page, but it stays **locked behind a "SOON" card** until it has premiered in class.

**Overview.** Over one year, from March to December, we follow **Yacine, 16**. His phone opens the whole world: he learns, he visits Tokyo without leaving his room, and he helps his grandfather send his very first voice message. But little by little, every time he chooses the screen over a real person, that person fades away. Not a rejection of technology, but a reflection on its two sides.

| | |
|---|---|
| **Look** | Flat, rounded 2D animation. Warm colours that slowly fade to a cold blue-grey room. An on-screen counter shows the month, Grandpa's unplayed messages and who is still around him. |
| **Characters** | **Yacine**, 16, always on his phone · **Mum & Dad**, his parents · **Grandpa**, turning 80, new to tech |
| **Sound** | A calm English narrator, short character lines, Grandpa's voice messages, a cold AI voice and soft piano kept low under the voices. |

## Features

- 🔒 Two original films in the hero section (version 1 and the full animated film), locked until the class premiere
- 🎬 Lazy-loaded YouTube embeds (thumbnail first, player on click)
- 💬 Branching interactive story with multiple endings
- 🧠 Mini-games, quiz, calculator and a printable digital pledge
- 📰 Live news feed via RSS (through the rss2json API)
- 🌗 Light / dark theme toggle
- ✨ Particle background, glitch titles, typewriter text, scroll-reveal animations and a boot sequence
- ♿ Skip link, semantic sections and ARIA labels
- 📱 Responsive layout for phones, tablets and desktops

## Tech stack

Pure front-end — **no framework, no build step, no dependencies**.

- **HTML5** — `index.html`
- **CSS3** — `css/style.css` (custom properties, animations, responsive grid)
- **Vanilla JavaScript** — `js/main.js` (all interactions) and `js/data.js` (story script, quiz questions, video list, RSS feeds)
- **Fonts:** Space Grotesk & JetBrains Mono (Google Fonts)

## Project structure

```
SILENT_ECHOES/
├── index.html                          # The whole page
├── css/
│   └── style.css                       # Styles, themes and animations
├── js/
│   ├── data.js                         # Content: story, quiz, videos, feeds
│   └── main.js                         # Interactivity and widgets
└── (films)                             # Added after the class premiere
```

## Run it locally

Just open `index.html` in a browser. For the live news feed and video embeds to behave best, serve it through a small local server:

```bash
npx serve .
```

(or `python -m http.server 8000`, then visit http://localhost:8000).

## Credits

Created as an English-class project on the theme of **digital humanity**.
Third-party videos (Netflix, Luke Culhane, Democracy Now!, DW…) and news headlines belong to their respective owners and are embedded or linked for educational purposes. Full references are listed in the *Sources & Credits* section of the site.
