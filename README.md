# Simpin Plays the 48 — Carousel Builder

A prototype production board for **Simpin Plays the 48**: Robert Greene's
*48 Laws of Power*, acted out by Simpin Ain't Easy — a panda — in image-slide
carousels (and, later, short videos).

Greene wrote the laws for kings and courts. Simpin runs them in the TikTok
guest box:

| Court | Guest box |
| --- | --- |
| Master | Host |
| Enemy | Troll |
| Courtesan | The woman he's simpin' for |
| The court | The live room |

Not a lecture — a panda living it. He follows the law, the room reacts,
and the end card names the law. The joke and the lesson land at the same time.

## Prototype status

- **Status: framework / prototype.** This package is the clean, portable
  starting point — episode run, slide structure, and rules — not a finished
  production app.
- `index.html` is a standalone page (no build step, no external assets)
  that presents the episode run, the first-12 queue, and the slide structure.
  Open it in any browser, phone first.
- The full builder spec (all 48 laws, editable fields, image/video prompt
  panels, ranges on every option, board view, export) lives in the source
  prompt this prototype was distilled from. That spec is the roadmap for
  building this out — see *Next steps*.

## How an episode works

One law per carousel post, 4 slides each (adjustable 3–6 in the full builder):

1. **Cover** — Simpin mid-scene. "Law #N" in gold at the top, hook line at
   the bottom. The law's **name never appears on the cover**.
2. **The setup** — the room situation. Simpin watching.
3. **The move** — Simpin plays the law. One line of dialogue.
4. **End card** — the law name in gold serif, the one-line court → guest-box
   translation, and a "next law" tease. The law name appears **only here**.

Format notes:

- Vertical slides, 1080×1350 or 1080×1920.
- Navy `#0a1628` / gold `#c9a227`, warm off-white text. Serif display for
  law names, clean sans for everything else.
- Captions gold, baked in. Law number on top; law name only on the end card.
- Episode order is **strongest first, not numerical** — but numbering stays
  true to Greene, so "Law #4" is always Greene's Law 4.
- The same episode map also works as 15–30 second videos
  (0–2s hook / 2–20s scene / 20–25s payoff / 25–30s end card);
  slides can become video frames later.

## The poison-law sidestep rule

Defense framing, always: Simpin recognizes the law, plays it clean, never cruel.

The **poison laws** — the dirty, manipulative ones — he does not play:

- **Law #7** — get others to do the work, take the credit
- **Law #11** — keep people dependent on you
- **Law #15** — crush your enemy totally

In those episodes, somebody runs the poison law **on** Simpin, and he
sidesteps it clean instead of doing it back. He knows the game;
he won't play dirty. That sidestep *is* the episode.

## Destination

The series posts on **Simpin's account** (@simpinaintez8 on TikTok).
Simpin's lane only — no cross-posting to other accounts.

Voice, where it appears: chill, confident, smooth, ain't pressed —
a panderer, not a pimp.

## First-12 queue (strongest first)

| Ep | Law | Name | The scene |
| --- | --- | --- | --- |
| 1 | #4 | Say less than necessary | Loud room, Simpin says one line, whole chat stops. "Man... where muh baby powder at?" |
| 2 | #16 | Raise your value through scarcity | Simpin leaves the box early. Chat begs him back. |
| 3 | #6 | Seek attention, stand out | Panda walks in mid-argument; now it's his room. |
| 4 | #9 | Win through actions, never argument | Troll argues; Simpin just compliments and wins the room. |
| 5 | #12 | Selective honesty and generosity to disarm | One honest compliment, host melts. |
| 6 | #21 | Play a sucker to catch a sucker | Simpin plays dumb; the troll exposes himself. |
| 7 | #5 | Guard your reputation | A rumor spreads; Simpin's receipts end it. |
| 8 | #44 | Disarm with the mirror effect | Mirrors the host's energy exactly; host loves him. |
| 9 | #36 | Ignore things you cannot have | Left on read, shrugs — fan club president energy. |
| 10 | #3 | Conceal your intentions | Nobody knows who he's simpin' for until the rose comes out. |
| 11 | #35 | Master the art of timing | Waits through the whole live, drops the line at the perfect second. |
| 12 | #48 | Assume formlessness | Shapeshifts through every room type. Same panda. |

Progress: **0 of 48 posted, 48 to go.** At three a week, the full run
finishes in about 16 weeks.

## Next steps for GitHub Pages

Nothing here is published yet. When ready:

1. Create a GitHub repository (name and public/private are open picks).
2. Push this folder's contents (`README.md` + `index.html`) to the repo root.
3. In the repo: **Settings → Pages → Deploy from a branch → `main` / root**.
4. The prototype goes live at `https://<username>.github.io/<repo>/` —
   a real link that opens anywhere, phone included.
5. Build out from the full builder spec: all 48 laws with editable slide
   fields, board view with status colors, listen-and-follow-along reading,
   caption/prompt export, and per-slide art.

## Open picks

- Repository name, and public vs. private.
- 48 individual shorts/carousels vs. 8 episodes of 6 laws.
- Voiceover vs. text-only scenes.
- Confirm Law #4 as episode 1.
