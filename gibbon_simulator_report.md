# Gibbon Simulator — Design, Data Sources, Logic & AI Utilization Report

**Author / Copyright:** Jonathan Wright (2026) — MIT License  
**Target Deliverable:** Single-file mobile-first HTML5 Canvas Game (`gibbon_simulator.html`)

---

## 1. Biological & Ecological Data Sources

All game mechanics, character traits, and fruit economy values are grounded in real-world primatology and Southeast Asian ecology:

| Game Element | Grounded Fact | Source |
| :--- | :--- | :--- |
| **Brachiation Speed Boost** | Gibbons are the fastest non-flying tree-dwelling mammals, reaching speeds up to **55 km/h (34–35 mph)** and clearing **12–15 m (39–50 ft)** between branches via ball-and-socket wrist joints. | [Gibbons Asia — Amazing Acrobats](https://gibbons.asia/amazing-acrobats/), [Smithsonian National Zoo](https://nationalzoo.si.edu/animals/news/how-long-are-gibbons-arms-and-more-gibbon-facts), [Wikipedia — Gibbon](https://en.wikipedia.org/wiki/Gibbon) |
| **Tailless Anatomy & Bipedal Walk** | Unlike monkeys (which have visible tails), gibbons are small apes with **no external tail** and arms ~1.5× longer than their legs. | [Smithsonian National Zoo](https://nationalzoo.si.edu/animals/news/how-long-are-gibbons-arms-and-more-gibbon-facts) |
| **Fruit Currency & Competition** | Gibbons are primarily frugivores (~2/3 fruit diet) in Southeast Asian rainforests and compete directly with monkeys (e.g., langurs and macaques) for canopy fruit. | [AZA Nutrition Guidelines](https://nagonline.net/wp-content/uploads/2024/01/Nutrition-Chapter-6-Diet-GIBBON-8.7.23.pdf), [IFAW](https://www.ifaw.org/animals/gibbons), [Mongabay](https://news.mongabay.com/2017/03/predator-mobbing-watch-gibbons-monkeys-team-up-to-fight-off-leopard/) |
| **Native Tropical Fruit Tiers** | 4 Southeast Asian fruits tiered by rarity: **Wild Fig** (`10` pts, common staple), **Rambutan** (`25` pts, Malaysia/Indonesia), **Mangosteen** (`50` pts, Sunda Islands), **Durian** (`100` pts, "King of Fruits"). | [Britannica — Gibbon](https://www.britannica.com/animal/gibbon-primate), [TasteAtlas](https://www.tasteatlas.com/best-rated-tropical-fruits-in-southeast-asia), [La Jolla Mom](https://lajollamom.com/exotic-asian-fruits/) |
| **Tiger Tail-Pulling Encounter** | Inspired by documented primate predator-harassment behavior (a Bornean gibbon pulling a clouded leopard's tail) and viral footage of a gibbon teasing juvenile tigers by their tails and ears. | [Borneo Nature Foundation](https://borneonaturefoundation.org/uncategorized/primates-show-cooperation-key-success-two-species-work-together-dangerous-predator/), [Reddit / r/videos](https://www.reddit.com/r/videos/comments/ymm8p6/gibbon_so_confident_in_its_agility_that_it_pulls/) |
| **Orangutan Sanctuary Cutscene** | Pays homage to orangutans sharing Southeast Asian habitats and the internet trope of orangutans hiding human-level intelligence (e.g., reading a magazine/book until spotted). | [Toronto Zoo — Kembali Reading](https://www.youtube.com/shorts/vB6tL7yEO_Y) |

---

## 2. Classic Console Game Design Influences

- **Donkey Kong (1981):** Inspired the multi-stage progression with a visual story arc, the static single-screen side-view arena for Stage 2 (vine ladders, tiered canopy platforms, patrolling hazard), and the end-of-level narrative cutscene ([Wikipedia — Donkey Kong](https://en.wikipedia.org/wiki/Donkey_Kong_(1981_video_game))).
- **Contra (1987):** Inspired tight arcade responsiveness, readable hazard telegraphs (`!` windup before tiger lunges), and escalating "Loop" replayability where each cleared run increases speed and enemy pressure.
- **Mobile Handheld / 16-Bit Portrait Framing:** Uses a crisp `240×320` logical pixel canvas with `imageSmoothingEnabled = false` and tactile on-screen D-pad + single-action button ergonomics.

---

## 3. Technical Logic & Architecture

1. **State Machine:** `TITLE → STAGE1 (Canopy Chase) → STAGE2 (Tiger's Tail) → CUTSCENE (Orangutan Sanctuary) → End Summary / Next Loop`.
2. **Stage 1 Physics:** Vertical auto-scroll (`38 + 8*(loop-1)` px/s) with vine proximity detection that boosts movement speed from `95` to `145` px/s (`235` px/s during `0.24s` dash) to simulate brachiation.
3. **Stage 2 Risk-Reward Loop:** Players drop down vine ladders behind the tiger (`dir` vector) to pull its tail (`< 24` px from tail tip), triggering a `1.35s` stun window to climb back above `y <= 92` for a `+0.5x` multiplier (up to `x3.0`).
4. **Audio Synthesis:** Zero external assets—uses Web Audio API square/triangle/sawtooth oscillators initialized on the first user gesture.
5. **Chrome Persistence (`localStorage` + Cookie Fallback):** Because Google Chrome blocks `document.cookie` on `file://` origins, `gibbon_simulator.html` uses `localStorage` as its primary persistence layer (`gibbon_sim_save_v1`) and falls back to `document.cookie` when served over HTTP/HTTPS ([SuperTokens](https://supertokens.com/blog/cookies-vs-localstorage-for-sessions-everything-you-need-to-know)).

---

## 4. AI Utilization Metric

- **Total User Prompts Required:** **1 prompt** (single-shot specification to complete playable build, MIT license, README, and grounded report).
- **Capabilities Demonstrated:** Consolidating biological research, classic arcade design synthesis, single-file mobile HTML5 game architecture, procedural pixel-art rendering, Web Audio chiptune synthesis, and documentation into a single structured prompt.
