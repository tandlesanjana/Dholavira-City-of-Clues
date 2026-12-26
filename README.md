# Dholavira: City of Clues 🏛️

> An interactive archaeological mystery game that turns the history and engineering of the Harappan city of Dholavira into an evidence-led exploration experience.

Explore a 3D reconstruction-inspired environment, investigate archaeological clues, and solve challenges based on the water-management systems and craft traditions of the Indus Valley Civilization.

## 🎮 About the Game

**Dholavira: City of Clues** places the player in the role of an archaeological investigator exploring the ancient settlement on Khadir Bet in the Great Rann of Kutch, Gujarat. The game combines exploration, evidence collection, interactive puzzles, and short learning activities to make archaeological concepts easier to understand.

Rather than presenting history as a collection of facts, the game follows an investigation cycle:

**Explore → Inspect → Collect Evidence → Solve a Challenge → Reconstruct → Learn**

The experience is designed as an educational *serious game*: gameplay is connected to archaeological themes, and the in-game archive provides supporting notes and source references.

## ✨ Key Features

### 1. Interactive 3D Exploration
- Explore a 3D environment inspired by the archaeological landscape and built structures of Dholavira.
- Switch between **third-person**, **isometric**, and **drone** camera perspectives.
- Use camera zoom, reset, focus, and time-of-day controls.
- Switch between the 3D exploration scene, a cinematic showcase, and a 2D cartographic survey-plan view.

### 2. Evidence-Based Investigation
- Inspect archaeological features and discover clues across the environment.
- Review evidence cards containing descriptions, archaeological context, materials, period information, and source citations.
- Track collected clues through the Evidence Board.
- Maintain an editable Field Notes journal during exploration.

### 3. Interactive Learning Missions

| Mission | Theme | Challenge |
| --- | --- | --- |
| **Restore the Water System** | Water management and civil engineering | Collect evidence and reconstruct the sequence of Dholavira's water-harvesting and storage network. |
| **The Artisan's Challenge** | Craft technology and material science | Explore carnelian bead production and reconstruct the use of specialist drill tools and techniques. |

The first mission focuses on the logic of water collection, sediment control, channels, reservoirs, and controlled access. The second introduces the materials and processes associated with Harappan bead-making.

### 4. Knowledge Archive
- Unlock topic-based Knowledge Cards as missions are completed.
- Explore additional topics including Dholavira's urban planning and the famous ten-sign Indus inscription.
- Read concise explanations connected to the game's evidence and references.

### 5. Progress and Accessibility
- Save game progress locally through the game's state-management system.
- Track collected evidence, completed missions, and unlocked knowledge.
- Use hints when a puzzle becomes difficult.
- Adjust difficulty, sound, and text size in Settings.
- Record pre-game and post-game knowledge-test scores through the Evaluation section.

## 🧭 How to Play

1. **Start the investigation** and enter the Dholavira exploration environment.
2. **Explore the site** and inspect highlighted archaeological features.
3. **Collect evidence** to add discoveries to the Evidence Board.
4. **Read the field notes and archive entries** to understand the historical context behind each clue.
5. **Complete the mission challenge** by arranging or selecting the appropriate components and sequence.
6. **Review the result** and unlock the related Knowledge Card.

## 🛠️ Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript |
| 3D rendering | Three.js |
| Build tool and development server | Vite 8 |
| Styling | Tailwind CSS 4 |
| Icons | Lucide React |
| Animation | Motion |
| Deployment configuration | Vercel |

## 📁 Project Structure

```text
Dholavira-City-of-Clues/
├── public/
├── src/
│   ├── assets/             # Visual assets
│   ├── components/
│   │   ├── common/         # HUD, archive, evidence and utility modals
│   │   ├── game3d/         # 3D scene, game HUD and inspection interface
│   │   ├── missions/       # Water and artisan mission components
│   │   └── screens/        # Start screen, map and game instructions
│   ├── context/            # Game state and progress management
│   ├── data/               # Missions, evidence, knowledge and quiz content
│   ├── types/              # TypeScript game types
│   ├── utils/              # Shared utilities and audio
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── index.html
├── package.json
├── tsconfig.json
├── vercel.json
└── vite.config.ts
```

## 🚀 Getting Started

### Prerequisites
- Node.js (18 or later recommended)
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/tandlesanjana/Dholavira-City-of-Clues.git
cd Dholavira-City-of-Clues
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL shown in your terminal. The Vite development server is configured to use port **3000**.

### Build for Production

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

Run the TypeScript check:

```bash
npm run lint
```

## ☁️ Deployment

The repository includes a `vercel.json` configuration for Vite deployment.

1. Import this GitHub repository into Vercel.
2. Set the framework preset to **Vite**.
3. Use `npm run build` as the build command.
4. Set `dist` as the output directory.
5. Deploy the project.

## 📚 Historical Context

Dholavira was a major Harappan settlement located on Khadir Bet in present-day Gujarat. Its archaeological remains provide evidence of carefully planned urban spaces, substantial stone architecture, water-management infrastructure, craft production, and the still-undeciphered Indus script.

The game uses these themes as the basis for its exploration and learning activities. Some interactions simplify complex archaeological systems into playable models; these reconstructions are intended to teach underlying concepts and should not be treated as exact simulations of every historical process.

## 🎯 Project Goal

To make archaeological heritage more approachable through interactive exploration and problem-solving, while encouraging players to connect historical evidence with engineering, technology, and everyday life in the ancient Indus Valley Civilization.

---

**Repository:** [tandlesanjana/Dholavira-City-of-Clues](https://github.com/tandlesanjana/Dholavira-City-of-Clues)
