---
title: "REMOVE"
slug: "remove"
shortDescription: "Chrome extension that lets you click any annoying piece of a page — popup, banner, sidebar, cookie bar — and keeps it gone on every visit."
coverImage: "https://images.unsplash.com/photo-1499951360447-b19be8fe80f5?auto=format&fit=crop&w=1600&q=80"
galleryImages:
  - "https://images.unsplash.com/photo-1499951360447-b19be8fe80f5?auto=format&fit=crop&w=800&q=80"
  - "https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=800&q=80"
technologies: ["JavaScript", "Chrome Extension", "CSS", "HTML"]
category: "Developer Tools"
githubUrl: "https://github.com/khizerarain/remove"
featured: true
status: "published"
createdAt: "2026-12-18T15:52:40Z"
---

# REMOVE

REMOVE is a Chrome extension that lets you delete a piece of a web page by clicking it — a popup, sticky banner, sidebar, cookie bar, or "recommended" section. You do not write filter rules. You point at the thing and click. The next time you open that site, it hides again on its own.

## Features

- **Click-to-remove** — pick any element with a crosshair (toolbar or Alt+Shift+X); it disappears and a rule is saved for that site.
- **Sticky per-site rules** — removals persist across visits and late-loading banners; each site has its own list.
- **Popup controls** — toggle removals for the current site, restore individual pieces, or re-pick when a layout changes.
- **Options + backup** — full rule list, sync storage usage, and JSON export/import.
- **Private by design** — rules stay in Chrome sync; no account and no phone-home.

## Tech stack

JavaScript powers the Manifest V3 extension, with content scripts for picker and apply logic, a background service worker, popup and options pages in HTML/CSS, and Chrome storage sync to keep rules local to the browser.
