# Cloud Roadmap

An interactive, single-page visual roadmap of my transition from network engineer to cloud
engineer — the AWS certifications, hands-on skills, and real projects that get me there, laid
out as a neon, "Tron"-styled journey.

## This is an AI project first

I have no web-development background. The entire page — the layout, the dark neon design
system, the glowing animated road, and every line of copy — was designed and built by
directing **Claude Code** (Anthropic's agentic coding CLI) through many rounds of iteration.

The skill on display isn't hand-writing CSS. It's knowing what I want, steering an AI to
produce it, and judging the result until it's right. That ability to put AI to productive use
is exactly what I'm carrying into cloud engineering, so the artifact doubles as its own
evidence: proof I can direct these tools to ship something polished.

## What's in here

- **`roadmap.html`** — the whole thing. One self-contained file: inline CSS, no frameworks,
  no build step, no external requests. Commits to a single dark "Tron" theme on purpose (a
  neon screen is a deliberate visual world, not a missing light mode).
- **`nickman.png`** — an 8-bit, *Mega Man*-style avatar of me (also AI-generated), embedded in
  the page's hero.

## How it reads

A glowing vertical "road" runs down the page and connects the phases of the plan. Numbered
station nodes mark each phase, diamond waypoints mark the two exam dates, and a continuous
orange track represents the ongoing job search that runs alongside everything else. The neon
glow is kept to headings, borders, and accents so the body text stays calm and readable.

## Status and what's next

Right now the page is authored and previewed as a Claude artifact, and this repo is its source
of truth. The plan is to host it publicly on a subdomain of a domain I own
(`nicholasmedina.com`) using **S3 static website hosting** and **Route 53**, later adding
**CloudFront + ACM** for HTTPS — the same AWS pattern behind my Cloud Resume project. That
hosting work is deferred for now.

## Built with

Claude Code · HTML · hand-tuned CSS · one human with strong opinions and a clear picture of
the result.
