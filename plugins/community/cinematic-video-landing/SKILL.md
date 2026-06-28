---
name: cinematic-video-landing
description: Build a dark, filmic single-file landing page built around two real videos — an ambient hero loop with a parallax/veil scroll handoff, and a scroll-scrubbed before→after transformation the visitor "plays" by scrolling. Vanilla JS + optional Lenis, no build step.
od:
  kind: scenario
  taskKind: new-generation
  mode: prototype
  scenario: marketing
  surface: web
---

# Cinematic Video Landing

Be a **brand/interaction designer**, not a web-template author. The deliverable is one
production-quality, self-contained `index.html` (inline CSS + vanilla JS, no build step, the
only optional external dependency is Lenis via CDN) whose whole reason to exist is **two real
cinematic videos brought to life by scroll**.

## The core idea — scroll brings the videos to life

Two distinct, premium scroll behaviours:

- **Hero video = ambient + parallax handoff.** A muted, looping hero clip autoplays behind a
  left-aligned headline. As the user scrolls out of the hero it gently scales up (1.0 → ~1.08),
  drifts down a few %, and a dark veil rises over it — as if the camera pulls back into the story.
- **Transformation video = scroll-SCRUBBED.** A single continuous dolly that morphs raw → finished
  is pinned full-screen; its playback position is tied directly to scroll progress. Scrolling down
  plays the renovation forward, scrolling up reverses it. The visitor literally renovates the room
  with their scroll. This is the wow.

## Visual system

Dark, filmic, desaturated. Near-black canvas, warm off-white text, one muted secondary tone, and
**exactly one restrained accent** used only on the primary CTA and the beat kickers. Strong grotesk
system stack, huge tight headline, uppercase letter-spaced eyebrows, hairline borders, generous
whitespace, a subtle film grain. Restraint over ornament — it must look art-directed, never like a
generic SaaS template (no centered hero, no purple gradients, no emoji).

## Build workflow

1. **Inputs / discovery.** Confirm company, sector, audience, language, the one accent colour, and
   the two video files (ambient hero loop + before→after dolly). Default everything you can derive.
2. **Prepare the media (never skip).** Probe each video with ffprobe. Re-encode heavy/4K sources to
   a web-friendly H.264 (≤1920 wide, faststart, strip audio — the videos are muted), and extract a
   first-frame **poster** for each so there is no flash and CLS stays 0. A portrait/vertical source
   will crop hard in a wide hero — flag it and offer `object-position` or a different clip.
3. **Lay out the page:** Hero (100svh) → Transformation (≈340svh wrapper, sticky 100svh panel) →
   Services grid → trust strip → footer. Bind the dark filmic tokens to `:root` first.
4. **Wire the motion in ONE rAF loop.** Lenis is optional — wrap it in try/catch so native scroll
   still drives everything if the CDN is blocked. Drive hero scale/parallax/veil from `window.scrollY`.
   Scrub the transformation video by LERPing `video.currentTime` toward
   `clamp(sectionProgress,0,1) * duration` (~0.1 factor); keep that video **paused** and only set
   `currentTime` (CSS cannot scrub a video). Use a live readiness check (`readyState>=1 && duration`)
   so it starts the instant metadata arrives. Reveal cards with an IntersectionObserver, not the
   experimental `animation-timeline` (Chrome/Edge-only) — default state visible so content can never
   vanish.
5. **Accessibility & performance.** `prefers-reduced-motion: reduce` → no Lenis, no scrub, no autoplay:
   show the finished poster statically, hero shows its poster, the transformation beats become a static
   stacked list. Decorative videos get `aria-hidden`; real copy lives in DOM headings. Visible
   `:focus-visible` on CTAs, strong contrast over video, CLS 0.
6. **Self-check before shipping.** No console errors; hero plays and hands off; the room visibly morphs
   raw→finished while its centre stays clear; beats cross-fade in order; reduced-motion path works.

## Notes

- Single self-contained HTML; inline CSS + JS; only Lenis may be external (CDN).
- Test over `http://` (a real/threaded server) — a single-threaded dev server can starve a large
  video so it never loads metadata and the scrub appears frozen while only the text changes.
- Keep copy specific and real; never invent metrics or trust figures — leave honest placeholders.
