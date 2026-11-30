# DESIGN.md — Pembina Kad Kahwin Digital

## Identity & Purpose
A focused Malaysian digital wedding invitation builder split into two workspaces: a structured editor on the left and a live mobile-ratio invitation preview on the right.

Dial: ENERGY 2 / RHYTHM 2 / MOTION 2

## Core Palette (Workspace Chrome)
- **Canvas & Surface:** Warm Stone (`#f5f5f4` / `#ffffff`) so the six wedding card templates inside the preview remain the visual focal point without color clash.
- **Primary Ink:** Deep Charcoal (`#1c1917`) for high-contrast editorial legibility across forms and labels.
- **Deliberate Accent:** Royal Burgundy (`#5c0a14`) paired with warm gold (`#e5c985` on dark, `#7c5e1c` on cream) echoing traditional Malaysian songket/walimatul urus stationery.

## Typography
- **Workspace UI:** `Plus Jakarta Sans` for crisp Malay form legibility and compact mobile labels.
- **Card Templates:** Paired per theme (`Playfair Display` for Royal/Botanical, `Cormorant Garamond` + `Great Vibes` for Floral/Terracotta, `Plus Jakarta Sans` for Minimal/Midnight, `Amiri` for Bismillah calligraphy).

## One-Line Decision Log (R-31)
- **Split-screen layout:** Editor controls and live phone preview stay side-by-side on desktop (and switch via 44px tabs on mobile) so every edit is verified immediately.
- **Warm neutral chrome:** Stone neutrals keep the builder calm so all 6 distinct wedding themes read accurately.
- **Selective elevation:** Shadows are reserved for the phone frame and export modal; form sections separate via thin borders and whitespace.
- **Controlled glassmorphism (R-10):** `backdrop-blur` is limited to the floating audio player inside the phone preview (1 element) so text over card imagery remains legible without blurring the entire interface.
- **Purposeful motion (R-19):** Only the invitation reveal transition (`fadeSlideUp`) animates on open, and all non-essential motion pauses under `prefers-reduced-motion: reduce`.
