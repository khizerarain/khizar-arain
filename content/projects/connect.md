---
title: "CONNECT"
slug: "connect"
shortDescription: "Chrome extension that spots AI-sounding posts on LinkedIn and X and hides them — entirely in the browser, no feed data sent anywhere."
coverImage: "https://images.unsplash.com/photo-1611162617474-5b21e879e113?auto=format&fit=crop&w=1600&q=80"
galleryImages:
  - "https://images.unsplash.com/photo-1611162617474-5b21e879e113?auto=format&fit=crop&w=800&q=80"
  - "https://images.unsplash.com/photo-1432888622747-4eb9a8f2c1a0?auto=format&fit=crop&w=800&q=80"
technologies: ["TypeScript", "Chrome Extension", "Vitest"]
category: "Developer Tools"
githubUrl: "https://github.com/khizerarain/connect"
featured: true
status: "published"
createdAt: "2026-12-17T00:16:44Z"
---

# CONNECT

CONNECT is a Chrome extension that spots posts on LinkedIn and X that read like AI-generated text and hides them for you. It runs entirely in your browser and never sends your feed anywhere.

## Features

- **Scores every post** for common AI-writing patterns — stock phrases, hook-then-moral structure, one-line-paragraph rhythm, heavy emoji and hashtag use, em dashes, emoji/arrow bullet lists, "It's not X. It's Y." framing, and engagement-bait endings.
- **Hides or blurs flagged posts** — a sensitivity slider controls how strict it is; hidden posts collapse into a small bar with a Show anyway button.
- **Counts what it hid** — per tab on the toolbar badge, and all-time in the popup.
- **Learns from you** — This is AI / This is wrong feedback updates a personal on-device model and remembers that specific post.
- **Private by design** — no network requests, no analytics, no remote models. Only the storage permission plus access to LinkedIn, X, and Twitter.

## Tech stack

TypeScript powers the extension, a heuristic feature scorer with online logistic regression handles detection and personalization, Vitest covers the scoring suite, and the Chrome Extension APIs (content scripts, popup, background, chrome.storage.local) keep everything local to the browser.
