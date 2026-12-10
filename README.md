# The New Career Ladder

**Building an AI-native career without losing the human edge**

Keynote by Mumit Khan, PhD, at the Annual General Meeting of the Bangladeshi Engineers & Computer Science Professionals of British Columbia (BECBC), 12 December 2026.

- **Slides:** https://mumit.github.io/ladder/
- **Starter kit:** https://mumit.github.io/ladder/kit/ (30-day plans by career stage, six prompts, an override-log template and a sign-off checklist; this is where the QR code in the talk points)

## What the talk covers

AI is automating the bottom rungs of the engineering career ladder (boilerplate, first drafts, lookups) and adding new ones at the top (framing the problem, directing AI, verifying and owning the result). The talk shows what that makes possible at every career stage, what it costs (skill atrophy, cognitive surrender, a loss of voice, the missing apprenticeship rungs), and five habits and a 30-day plan for staying on the right side of it.

The animations in the talk are real computations, not stock footage: potential flow around a Joukowski aerofoil, a genetic algorithm evolving a Jansen-style walking linkage, a crank-slider force study, and a cross-entropy search learning a throw inside a physics model.

## Presenting

Open `index.html` in a browser (Chrome or Edge recommended).

| Key | Action |
| --- | --- |
| → / Space | Next build or slide |
| ← | Back |
| F | Full screen |
| S | Speaker view: notes, timer, next slide (open from `index-with-notes.html`) |
| Esc | Slide overview |

Slides open on a link with `#/n`, for example `https://mumit.github.io/ladder/#/7`.

The published `index.html` has no speaker notes. The notes version, `index-with-notes.html`, is kept out of this repository on purpose: put it in the same folder on your own machine and present from there.

To run it locally with videos autoplaying reliably, serve the folder rather than opening the file directly:

```
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Files

```
index.html          the talk (no speaker notes)
kit/index.html      the starter kit
assets/             backgrounds, drawings, QR code, and the four looping MP4 clips
reveal/             reveal.js 5.1.0 (MIT licence, see reveal/LICENSE)
```

## Credits

- Built with [reveal.js](https://revealjs.com) (MIT licence).
- Fonts: Gelasio, Carlito and Inconsolata from Google Fonts (SIL Open Font License), with Georgia, Calibri and Consolas used where installed.
- "I would rather be the architect than the person putting up drywall" and the point about measuring impact rather than lines of code or tokens are from Kelsey Hightower's re:Invent 2026 talk "What AI can't automate".
- The Tesla FSD v15 details referenced in the talk are from Tesla's release notes as reported by Not a Tesla App, December 2026.

Slides, text, drawings and animations © 2026 Mumit Khan.
