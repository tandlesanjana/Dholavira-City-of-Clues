<p align="center">
  <img src="https://raw.githubusercontent.com/tandlesanjana/Dholavira-City-of-Clues/main/docs/dholavira-readme-banner.svg" alt="Dholavira: City of Clues — The past is hiding clues. Can you uncover them?" width="100%" />
</p>

<p align="center">
  <a href="https://dholavira-city-of-clues.vercel.app/"><img src="https://raw.githubusercontent.com/tandlesanjana/Dholavira-City-of-Clues/main/docs/explore-3d-world.svg" alt="Explore the 3D World" width="32%" /></a>
  <a href="https://dholavira-city-of-clues.vercel.app/"><img src="https://raw.githubusercontent.com/tandlesanjana/Dholavira-City-of-Clues/main/docs/investigate-clues.svg" alt="Investigate and Discover Clues" width="32%" /></a>
  <a href="https://dholavira-city-of-clues.vercel.app/"><img src="https://raw.githubusercontent.com/tandlesanjana/Dholavira-City-of-Clues/main/docs/learn-through-history.svg" alt="Learn Through History" width="32%" /></a>
</p>

<p align="center">
  <a href="https://dholavira-city-of-clues.vercel.app/"><strong>▶ Play the experience</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/tandlesanjana/Dholavira-City-of-Clues"><strong>View source code</strong></a>
</p>

---

<p align="center">
  <img src="https://raw.githubusercontent.com/tandlesanjana/Dholavira-City-of-Clues/main/docs/sand-dune-divider.svg" alt="Layered, textured sand dunes" width="100%" />
</p>

## 🧩 Your Mission, Investigator!

What can a reservoir reveal about an ancient civilization? How were carnelian beads made? What stories are hidden among the ruins of Dholavira?

Step into the role of an archaeological investigator. Explore a 3D environment inspired by the Harappan settlement, inspect archaeological features, gather evidence, and solve interactive challenges based on the engineering and craftsmanship of the Indus Valley Civilization.

**This is history you investigate, not just history you read.**

## 🎮 How the Investigation Unfolds

<p align="center">
  <strong>🧭 EXPLORE</strong> &nbsp; → &nbsp;
  <strong>🔎 INSPECT</strong> &nbsp; → &nbsp;
  <strong>📜 COLLECT EVIDENCE</strong> &nbsp; → &nbsp;
  <strong>🧠 SOLVE</strong> &nbsp; → &nbsp;
  <strong>🏺 RECONSTRUCT</strong> &nbsp; → &nbsp;
  <strong>💡 LEARN</strong>
</p>

### Explore the ancient city

- Move through a 3D environment using third-person, isometric, and drone camera perspectives.
- Switch to a cinematic showcase or a 2D survey-plan view.
- Inspect highlighted archaeological features and discover evidence in context.

### Investigate and learn

- Collect evidence cards with details about materials, periods, and sources.
- Track discoveries on the Evidence Board and record observations in Field Notes.
- Explore the Knowledge Archive for topics such as urban planning and the Indus script.
- Use hints and adjustable settings to support the investigation.

## 🏺 Choose Your Investigation

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💧 Mission 01</h3>
      <h3>Restore the Water System</h3>
      <p><strong>Investigation theme:</strong> Water management &amp; civil engineering</p>
      <p>Dholavira is renowned for its water-management infrastructure. Examine clues to understand how water could be collected, channelled, managed, and stored across the settlement.</p>
      <p><em>Your task: connect the evidence and reconstruct the water system.</em></p>
    </td>
    <td width="50%" valign="top">
      <h3>💎 Mission 02</h3>
      <h3>The Artisan's Challenge</h3>
      <p><strong>Investigation theme:</strong> Craft technology &amp; material science</p>
      <p>Follow the story of Harappan craftsmanship through carnelian bead production. Investigate materials, specialist tools, and the techniques behind this ancient craft.</p>
      <p><em>Your task: examine the evidence and reconstruct the craft process.</em></p>
    </td>
  </tr>
</table>

## 🕹️ How to Play

1. **Enter the site** — Start your investigation in the Dholavira environment.
2. **Explore carefully** — Move around and inspect highlighted archaeological features.
3. **Gather clues** — Add discoveries to your Evidence Board.
4. **Connect the evidence** — Use Field Notes and Knowledge Archive entries to understand the context.
5. **Complete the mission** — Arrange or select the right components and sequence to solve the challenge.
6. **Reflect on what you learned** — Review your result and the related Knowledge Card.

---

## 🧰 Technology & Implementation

| Area | Tools |
| --- | --- |
| Frontend | React 19, TypeScript |
| 3D environment | Three.js |
| Build tooling | Vite 8 |
| Styling | Tailwind CSS 4 |
| Animation | Motion |
| Icons | Lucide React |
| Generative AI integration | Google GenAI SDK |
| Deployment | Vercel |

### Project structure

```text
Dholavira-City-of-Clues/
├── docs/                   # README banner, dune navigation & divider artwork
├── public/images/          # Visual assets used by the experience
├── src/
│   ├── components/
│   │   ├── common/         # Evidence, archive, notes & utility interfaces
│   │   ├── game3d/         # 3D scene, HUD & archaeological inspection
│   │   ├── missions/       # Water system & artisan challenges
│   │   └── screens/        # Start screen, map & instructions
│   ├── context/            # Game state and progress
│   ├── data/               # Mission, evidence & learning content
│   ├── types/              # TypeScript types
│   ├── utils/              # Shared utilities
│   ├── App.tsx
│   └── main.tsx
├── package.json
├── index.html
├── tsconfig.json
└── vite.config.ts
```

## 🚀 Run It Locally

### Requirements

- Node.js (18 or later recommended)
- npm

### Setup

```bash
git clone https://github.com/tandlesanjana/Dholavira-City-of-Clues.git
cd Dholavira-City-of-Clues
npm install
npm run dev
```

Open the local address printed in your terminal. The development server uses port **3000**.

### Useful commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Create the production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run the TypeScript check |

## ☁️ Deployment

This project is deployed on [Vercel](https://vercel.com/).

To deploy your own copy:

1. Import the repository into Vercel.
2. Select **Vite** as the framework preset.
3. Set the build command to `npm run build`.
4. Set the output directory to `dist`.
5. Deploy your project.

---

## 📜 A Note on History

Dholavira was a major Harappan settlement on Khadir Bet in present-day Gujarat. Its remains provide evidence of planned urban spaces, stone architecture, water-management infrastructure, craft production, and the still-undeciphered Indus script.

The game translates selected archaeological themes into interactive learning activities. Some systems are simplified into playable models; they are educational interpretations, not exact simulations of every historical process.

## 🎯 Why This Project?

The aim is to make archaeological heritage more approachable through exploration and problem-solving — and to help players discover the connections between history, engineering, technology, and everyday life in the ancient Indus Valley.

<p align="center">
  <strong>🗝️ Every clue tells a story. Every discovery brings the past closer.</strong>
  <br /><br />
  Made with curiosity for the mysteries of the past.
  <br />
  <a href="https://dholavira-city-of-clues.vercel.app/">▶ Play Dholavira: City of Clues</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/tandlesanjana/Dholavira-City-of-Clues">⭐ Explore the repository</a>
</p>
