# Design Reference: theory applied to Severus work

Operational synthesis of the three "101" PDFs by The Digital Designer (kept untracked in `design theories/`): design principles, typography, color theory. The distilled theory lives in the second brain ([[Design Principles 101]], [[Typography 101]], [[Color Theory 101]]); this document turns it into rules that bind during UI design and development in this repo. Read alongside `docs/FEATURE_MAP.md` (what every surface is) and the `typography` / `impeccable` skills (how to execute and audit craft).

## Ground truth: what the current system already decides

The token system in `desktop/src/styles.css` is the codified repetition principle. New UI extends it; nothing here is a proposal, all of it is measured:

| System decision | Where | Principle it implements |
| --- | --- | --- |
| Surface ladder: `#050505` canvas, `#08080a` inset, `#0e0e10` surface, `#141416` raised, `#1a1a1e` overlay; objects sit lighter than the canvas | `desktop/src/styles.css:10-17` | Negative space made systematic; iOS dark elevation; monochromatic scheme |
| Materials: `--material-chrome` / `--material-modal` translucent fills with `--blur-chrome` / `--blur-modal`; blur only where a layer floats over other content | `desktop/src/styles.css:19-24` | Depth through translucency; opaque panes never fake glass |
| Text hierarchy: `#f2f2f0` primary, `#a1a19e` muted, `#787875` faint; white accent | `desktop/src/styles.css:33-39` | Contrast as reading order, not decoration |
| Pairing: Geist (voice) + JetBrains Mono (machine data) | `desktop/src/styles.css:69-70` | One family per job; mono only because it carries real data |
| Radii ladder: 6 / 10 / 14 / 20 px + pill | `desktop/src/styles.css:80-85` | iOS-proportioned geometry; one scale, no magic numbers |
| Depth: soft diffuse shadows with 1px inner top-edge highlight + z-index ladder (`--z-nav` 20 to `--z-toast` 60) | `desktop/src/styles.css:87-98` | Hierarchy extended into depth; light catches raised edges |
| Motion: `--ease-out` exponential, `--ease-spring` on press, 120/180/240 ms duration tokens | `desktop/src/styles.css:100-104` | One authored feel; controls answer the hand |
| Body leading 13px / 1.5; metadata 10px / 1.4 | `desktop/src/styles.css:126-127`, `desktop/src/styles.css:204-205` | Leading builds texture and hierarchy |
| Information-only color: six muted tag hues (blue, rose, green, gold, violet, amber) | `desktop/src/lib/colors.ts:6-13` | Tones not pure hues; color carries meaning |
| Freshness fade: `fade()` blends hue toward canvas `#050505`, 45-day half-life | `desktop/src/lib/colors.ts:20-34` | Luminance modulation; hue stays stable |

## Working rules

**Layout before styling.** Arrange first, decorate never. A bad arrangement cannot be rescued by color or type on top of it (Design Principles 101, principle 1). Every new surface starts as an arrangement decision: what are the regions, what dominates, what recedes.

**Alignment is shared edges.** Elements align to the grid or to another element, never to the eye. Spacing stays on the existing scale; if a needed value is missing, that is a token decision, not a one-off magic number.

**Hierarchy is a stated reading order.** For any panel or view, the implementer can say in one sentence what the eye hits first, second, third. Express it with weight, case, size and the text greys; in this dense cockpit UI, large size jumps are usually impossible, so hierarchy comes from weight and case and color before size. Where size steps are used on display surfaces, adjacent steps stay at roughly 1.25x or more or they read as a mistake ([[Typography Anti-Slop]]).

**Negative space is a budget.** When a panel feels crowded, remove before adding. Nothing new enters a surface without something else yielding room.

**Balance: intentional, not symmetric.** Asymmetry is fine when the weight distribution is deliberate; the test is whether the composition looks decided.

**Contrast with intent.** Text passes WCAG contrast on its actual surface. Difference between states must survive in more than one channel (position, weight, shape) so it does not depend on color alone.

**Typography mechanics.** Flush left is the default for UI text; keep the ragged edge balanced and no widows. Centered only where row length variation is deliberate. Justified is effectively banned in app UI. Kerning concerns display-size type only; UI text relies on tracking, with uppercase micro-labels tracked out (existing pattern: `desktop/src/styles.css:899-902`). Punctuation per house style: hyphens only, no en or em dashes, anywhere.

**Color discipline.** The chrome stays monochrome; color is information. New hues enter only as muted tones through the palette in `desktop/src/lib/colors.ts`, never as decoration, and a new hue must answer "what does it inform on?" Combination rules for any multi-color surface (marketing pages, client work): pick the scheme, then pick the dominant, then let the rest accent. Screens are RGB; print artifacts get a CMYK check before handoff ([[Color Theory 101]]).

**Repetition is the default, novelty is the argument.** A new pattern must justify why an existing token or component cannot do the job. This is also the anti-slop interchangeability test: if swapping the new treatment for the existing one loses nothing, the novelty was decoration.

## Pre-delivery checklist (UI changes)

1. Arrangement decided before styling; regions and dominance stated.
2. Spacing on the token scale; no magic numbers.
3. Shared edges everywhere; nothing floats.
4. Reading order stated and encoded (weight, case, size, greys).
5. Something removed or yielded for every addition.
6. WCAG contrast holds on the actual surface color.
7. One family per job; mono only for machine data; no default-weight headlines.
8. Leading per the established scale; no collisions.
9. Color: information only in the chrome; new hues are palette tones with an information answer.
10. Reuse checked before novelty; new patterns carry a justification.
11. Zero emoji, zero en/em dash, in UI copy and code (hard constraints).
12. `npm run verify:ui` run and evidence captured in `reports/ui-verification/` per the Universal UI Verification Directive.

## Application beyond the app

The same rules govern artifacts produced from this workspace: client sites (Habi-style editorial identities), posters and print (RGB design, CMYK verify), banners, and presentations. The theory notes in the second brain carry the source detail; this file carries the binding version.
