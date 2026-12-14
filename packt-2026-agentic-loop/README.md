# Build Your Own Agentic Loop

Packt keynote (Airmeet), 14 Dec 2026. Organised by Aaron Lazar.

A teaching deck on what an agentic loop is, what always-on agents need,
and how to build a loop you can run yourself: trigger, act, verify, decide, repeat.

## Run

```bash
pnpm install
pnpm dev
```

## Export

```bash
pnpm build
pnpm export:pdf
```

High-fidelity PNG export for review:

```bash
slidev export slides.md --format png --scale 2 --dark --per-slide --output review
```

## Notes

- Theme: slidev-theme-eloc, dark, 1280x720, `devsum-slide` layout class.
- Speaker notes live in each slide (press `P` in Slidev).
- No talk clock times on slides. Timing stays in notes only.
