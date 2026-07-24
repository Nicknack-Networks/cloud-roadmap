# Cloud Roadmap — Claude Code instructions

A single-page, dark neon "Tron"-styled visual roadmap of my network-to-cloud career
transition. It's an **AI project**: the whole page was built by directing Claude Code, and
that — not the HTML itself — is the skill it demonstrates. Treat it as a portfolio piece
shown to a broad IT audience (employers, recruiters, other engineers).

## The one workflow that matters

`roadmap.html` is **not a complete web page** — it's a *fragment*. It has no `<!doctype>`,
`<html>`, `<head>`, or `<body>` of its own; it starts with a `<title>` and a `<style>` block.
That's deliberate: the file is published through Claude Code's **Artifact tool**, which wraps
the fragment in the full HTML skeleton at publish time. So don't "fix" the missing document
scaffolding — it would double up.

To change the page and see it live:

1. Edit `roadmap.html` here.
2. Publish it with the Artifact tool.

The live artifact URL is:
`https://claude.ai/code/artifact/8c95817b-a8e3-46ae-b658-333afea65767`

Publishing the **same file path within one session** redeploys to that same URL. From a *new*
conversation, pass that URL as the Artifact tool's `url` argument to update in place — otherwise
a fresh conversation mints a brand-new URL. Publish metadata used so far: favicon `🛣️`, and a
one-line description of the page.

## The sprite

`nickman.png` is an 8-bit *Mega Man*-style avatar (AI-generated) shown in the hero. The repo
keeps it as a standalone, optimized ~350 KB / 560px file, but inside `roadmap.html` it is
**embedded as an inline base64 data-URI**, not referenced as a file — because the Artifact
tool's strict CSP blocks external assets. To swap the sprite: replace `nickman.png`, resize/
optimize it (PIL works: downscale to ~560px, `optimize=True`), then re-encode to base64 and
replace the `data:image/png;base64,...` string on the `<img class="avatar">` element.

## Design system (so edits stay consistent)

- **Dark-committed, single theme on purpose.** This is a neon screen — it forces its own dark
  palette regardless of the viewer's light/dark setting. That's a deliberate visual world, not
  a missing light mode. Don't add a light theme.
- **Per-phase color via `--pc`.** Each road phase sets a `--pc` custom property (`.p1`..`.p5`,
  plus `.pm`/`.pap`/`.pend` for waypoints and the job-search track); cards, nodes, and tags all
  read `--pc` so a phase recolors from one line. Phase palette: SAA cyan, Developer azure, Cloud
  Resume pink, Personal Projects violet, Beyond green, Job Search orange.
- **Glow lives on accents only** — headings, borders, nodes. Body text stays a calm light grey
  for readability. Keep it that way.
- **The road** is the vertical `.journey` of `.stop` rows; each stop has a `.gutter` (the dashed
  neon line + a `.node` circle or `.way` diamond) and a `.content` card. The line is truncated
  at the first node (`.stop.p1`) and the terminus (`.stop.pend`) so it doesn't run through the
  circles.
- **Self-contained**: inline CSS only, no frameworks, no external fonts/CDN/images. Motion is
  gated behind `prefers-reduced-motion`.

## Voice

First-person, relaxed but professional — like a capable person talking, not a cover letter and
not clipped ad-copy. The two hero intro paragraphs (the `.lede` blocks) are the tone benchmark;
match new copy to them.

## Guardrails

- **No status encoded.** The dates on the page are *targets*, not progress. Never turn this into
  a progress tracker.
- Content of the plan (phases, dates, courses) is mine to decide — advise, don't silently
  rewrite the substance.

## Deferred: public hosting

Hosting on a subdomain of `nicholasmedina.com` was scoped and parked. When revived, the plan is
**S3 static website hosting + Route 53** (the same pattern already proven at
`resumestatic.nicholasmedina.com`), later adding **CloudFront + ACM** for HTTPS. Two things must
happen first: convert `roadmap.html` from a fragment into a **complete standalone document**
(add `<!doctype>`, `<html>`, `<head>` with meta/title, `<body>`), and rename it **`index.html`**
so S3 serves it as the subdomain's front door. The de-inlined sprite could then become a real
`<img src>` file again instead of base64. See `pm/decisions.md` (2026-07-23) for the reasoning.
