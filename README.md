<div align="center">

# 🎄 Secret Santa Noir Arcade 🎅

### *A Christmas gift that unwraps into a midnight detective arcade.*

![Status](https://img.shields.io/badge/status-ready_to_play-C6A56B?style=for-the-badge&labelColor=0b0906)
![Type](https://img.shields.io/badge/type-single_file_app-922E42?style=for-the-badge&labelColor=0b0906)
![No Build](https://img.shields.io/badge/build_step-none-6E9A7F?style=for-the-badge&labelColor=0b0906)
![Made With](https://img.shields.io/badge/made_with-HTML%20%2B%20CSS%20%2B%20JS-E9E1D2?style=for-the-badge&labelColor=0b0906)

❄️ · 🕯️ · 🔍 · 🎁 · 🚔 · 🕵️ · ❄️

</div>

---

## 🎁 Open the gift

Snow falls. A ribboned box waits in the dark. Click it — or press and hold
anywhere to make the snow thicken and swirl — and the box opens into
something else entirely: **a private detective agency, lit for Christmas,
wrapped around three very different kinds of trouble.**

> *"Some gifts come wrapped. Others come with a mystery."*

---

## 🕵️ What's inside

| | |
|---|---|
| 🔍 **The Case Files** | Five full murder investigations — crime scenes, suspects, interrogations, a deduction board, and a verdict that actually has to be earned. |
| 🚔 **Night Heist** | A noir thief-vs-police maze chase. Four cops, four personalities, one very bad night to get caught. |
| 🔫 **Precinct Siege** | A wave-based arcade shootout. Ten kinds of robber, six weapons, grenades, and a riot shield you actually have to outsmart. |

---

## 🎄 The Case Files — five nights, five mysteries

<div align="center">

| № | Case | Setting | Difficulty |
|:-:|------|---------|:----------:|
| 1 | **The Velvet Curtain** | A Christmas gala, a locked study | 🟢 Challenging |
| 2 | **The Midnight Express** | A snowbound overnight train | 🟡 Moderate |
| 3 | **The Ivory Gallery** | A museum vault, after hours | 🟠 Hard |
| 4 | **The Long Night** | A remote observatory, a meteor shower | 🔴 Very Hard |
| 5 | **The White Room** | A blackout, a wine cellar, a lie worth unravelling | ⚫ Expert |

</div>

<details>
<summary>🔦 How each case actually works (click to peek, no spoilers)</summary>
<br>

- 🕯️ **Examine the crime scene** — every clue is clickable, and some reward a second, closer look.
- 📁 **Build your evidence archive** — physical, documentary, digital, and testimonial clues, each with its own story.
- 💬 **Interrogate every suspect** — questions unlock as you present the right evidence at the right time.
- 🧵 **Work the Deduction Board** — pin evidence to suspects and name exactly what each clue proves.
- ⏱️ **Reconstruct the timeline** — spot the one contradiction that breaks the case open.
- 💡 **Stuck? Ask for a lead** — five hint levels, each with an honest cost to your final score.
- ⚖️ **File your accusation** — suspect, motive, method, and the evidence to back it up. Get it wrong, and you'll have to explain yourself.

</details>

---

## 🎮 Play it

**Locally** — just open the file. No install, no server, no fuss.

```bash
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Or serve it properly if you prefer:

```bash
npx serve .
# or
python3 -m http.server 8000
```

**Deploy it** — it's a static site, so it deploys anywhere in about thirty seconds.

<details>
<summary>▲ Vercel</summary>
<br>

1. Push this repo to GitHub.
2. Import it in Vercel.
3. Framework preset: **Other** · Build command: *(leave empty)* · Output directory: `/`
   *(`vercel.json` is already set up for you.)*

</details>

<details>
<summary>◆ Netlify</summary>
<br>

1. Drag this folder onto the Netlify dashboard, or connect the repo.
2. Build command: *(leave empty)* · Publish directory: `/`

</details>

---

## 🧦 Under the tree (tech notes)

No frameworks, no bundlers, no dependencies — the whole thing is **one
self-contained `index.html`**:

- 🎨 Every illustration is inline **SVG**, **CSS**, or hand-drawn on a **Canvas**.
- 🔊 Every sound effect is **synthesized live** with the Web Audio API — zero audio files.
- 💾 Progress, scores, and ranks persist safely in `localStorage`, with versioning and fallbacks so a corrupted save never breaks the app.
- ♿ Reduced-motion preferences are respected throughout.

```
📁 secret-santa-noir-arcade/
├── index.html      ← the entire application
├── vercel.json     ← one-line static deploy config
├── .gitignore
└── README.md       ← you are here
```

---

<div align="center">

🕵️ *Three challenges. Three stories. One night to prove yourself.* 🕵️

❄️ 🎄 🔔 🎁 🔔 🎄 ❄️

</div>
