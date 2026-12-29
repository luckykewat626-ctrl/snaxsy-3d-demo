# How We Designed Snaxsy

Snaxsy (`@snaxsy_snacks_cafe`, Polipather / Gwarighat Main Road, Jabalpur) is a late-night cafe and fast-food hangout open until **1:30 AM**. The idea in one line: **make the crunch, cheese pull, and cold-coffee chill hit before the customer even steps out.**

This document is the blueprint behind the Snaxsy 3D-style website showcase, adapted from the storytelling structure of the Dada Bhai Biriyani showcase and redesigned specifically for **Snaxsy's fast-food menu, late-night energy, and actual shopfront palette**.

![Snaxsy real storefront in Jabalpur](assets/snaxsy-storefront.jpg)

## Contents

1. [Three core ideas](#1-three-core-ideas)
2. [The look & brand tokens](#2-the-look--brand-tokens)
3. [Part by part](#3-part-by-part)
4. [Single-file technical architecture](#4-single-file-technical-architecture)
5. [What to build first](#5-what-to-build-first)

---

## 1. Three core ideas

**One craving leads the tour.** Just like a single copper pot carried the Dada Bhai experience, Snaxsy's hero dish flies off the turntable ring, lands on the dark walnut table, expands layer by layer into the Savage Burger, and gets packed into the takeaway box.

**Built for late-night mobile scrollers.** Snaxsy gets discovered on Instagram Reels and Swiggy/Zomato between 6 PM and 1 AM. Every section fits on one viewport, responds smoothly to thumb swipes, and keeps buttons large and obvious.

**Crispy textures over gimmicks.** Glossy melted cheddar, toasted sesame buns, golden peri-peri fries, ice droplets on cold coffee, and matte kraft packaging do the heavy lifting—never loud cartoon clutter.

---

## 2. The look & brand tokens

Taken straight from Snaxsy's real storefront and logo (wood-slat interior, burgundy awning, thick espresso-outlined cream lettering, golden fries, amber tagline):

| Token | Hex | Where it's used |
|---|---|---|
| `--bg-cocoa` | `#241108` | Calm primary dark background across core sections |
| `--bg-walnut` | `#3D1F10` | Wood-grain surfaces, cafe table, subtle paneling |
| `--accent-awning` | `#7C223B` | Signature maroon awning accent, Midnight poster, box band |
| `--accent-cheddar` | `#F29F05` | Active states, stamped price seals, fiery highlights, CTA glow |
| `--accent-cream` | `#FFF3D9` | Logo fill, primary display headings, menu book pages |
| `--accent-mint` | `#3BB2A6` | Cool contrast strictly for iced coffee / Blue Ocean Mojito states |

**Typography pairing:**
- Display headings: bold, rounded, chunky editorial serif or slab (`Fraunces` / `Bricolage Grotesque` / `Fredoka` bold) echoing the playful Snaxsy logo
- UI & prices: crisp geometric sans (`Plus Jakarta Sans` or `DM Sans`) with `tabular-nums` so cart totals never jitter

**Lighting rule:** Keep 70% of the page calm roasted cocoa with a subtle soft-angled awning/slat shadow pattern behind the food. Reserve saturated reds, golds, and teals for the **Offer Posters** and **active dish floor glow**.

---

## 3. Part by part

### The opening
Cream screen (`#FFF3D9`). The Snaxsy badge—burger, fries, thick shake, and chunky cream wordmark—draws and pops in fast (< 1.2s). The cream curtain slides up like an awning to reveal the warm glowing snack turntable.

### The ring of cravings (Hero)
Five signature items sit on a brushed brass/amber-rimmed circular platter resting over dark walnut wood:
1. **Veg Cheese Burger** (`₹90`) — warm cheddar amber glow
2. **Cheesy Loaded Fries** (`₹149`) — bright golden glow
3. **Paneer Pizza 8"** (`₹190`) — oven tomato-crimson glow
4. **Peri Peri Paneer Popcorn** (`₹169`) — smoky chili-orange glow
5. **Signature Cold Coffee** (`₹119`) — chilled caramel-mocha glow

Dragging rotates the ring like a heavy lazy Susan; snapping to front updates title, tagline, price, and ambient floor light.

### Set your table
The selected hero dish swoops down onto a round walnut table inspired by Snaxsy's actual wooden dine-in wall and cane stools. A compact quick-add rail beside it lets visitors toss on Grilled Sandwiches, Peri Peri Fries, Paneer Popcorn, Hot Coffee, Iced Tea, or Blue Ocean Mojito. Every added dish glides onto its own coordinate on the table.

### Layer by layer
A scroll-pinned breakdown of the **Savage Cheese Burger** with one huge background word per step:
`Stack` → `Bun` → `Patty` → `Sauce` → `Cheese` → `Crunch` → `Serve`

### The menu book
A dark espresso leatherette menu binder with gold-stamped `"SNAXSY"` opens smoothly as you scroll into it. Three tabbed chapters inside on warm cream paper:
- **01 · Savage Bites** (Burgers & Grilled Sandwiches)
- **02 · Cheesy & Crisp** (8" Pizzas, Loaded Fries, Paneer Popcorn, Quick Chinese)
- **03 · Cold & Fizzy** (Cold Coffee, Hot Coffee, Iced Tea, Blue Ocean Mojito)

### The combos
Four kraft-and-cream paper cards side by side with overflowing food visuals:
- **Solo Bite** (1 person)
- **Cafe Duo** (2 people)
- **Gwarighat Squad** (4 people)
- **Late-Night Feast** (8 people)

### Pack the box
Open matte-black & kraft takeaway box seen from above next to a printed thermal cafe bill. Every quantity change drops or removes items inside the box in real time. Clicking **"Seal my order"** folds the flaps shut, wraps a maroon-and-amber tape band, stamps `"CRUSHED & PACKED"`, and clearly notes **"Demo preview — order directly at +91 93037 06010 or Swiggy."**

### The offers
Five swipeable full-screen posters with bold one-word titles:
1. **Midnight** (Maroon `#7C223B` — Cheesy Fries + Cold Coffee, `11 PM – 1:30 AM`)
2. **College** (Cheddar Amber `#D97706` — Veg Cheese Burger + Peri Peri Fries + Iced Tea)
3. **Monsoon** (Deep Teal `#0F5257` — Hot Coffee + Veg Grilled Sandwich)
4. **Weekend** (Espresso Gold `#3D1F10` — Paneer Pizza 8" + Paneer Popcorn)
5. **First Bite** (Berry Red `#9F1239` — Flat ₹50 off demo welcome seal)

### The last screen
Back to the glowing awning-lit wood counter at night: breathing amber bulb warmth behind the Snaxsy logo, Jabalpur address (`Near Sam Mall, Gwarighat Main Road, Polipather`), live hours (`12:30 PM – 1:30 AM`), call button (`+91 93037 06010`), and Instagram link (`@snaxsy_snacks_cafe`).

---

## 4. Single-file technical architecture

To run cleanly everywhere (including instant in-chat `html_app` previews, mobile browsers, GitHub Pages, or Netlify drop):

```text
index.html (single self-contained file)
├── <style>
│   ├── Brand CSS variables (:root tokens)
│   ├── Full-viewport snap/scroll sections (100svh)
│   ├── 3D perspective stage, turntable ring & card tilt rules
│   ├── Burger explode layer transforms tied to --scroll-p
│   └── Responsive mobile stack (@media max-width: 768px) + prefers-reduced-motion
├── <body>
│   ├── Opening curtain + SVG/text logo mark
│   ├── Sticky glass top bar (logo, section links, sound toggle, cart pill)
│   ├── 8 sections (#hero, #table, #layers, #menu, #combos, #box, #offers, #footer)
│   └── Inline toast notification container (no alert/confirm/prompt)
└── <script>
    ├── DATA: dishes, combos, offers, layer steps, real Snaxsy outlet info
    ├── STATE: single shared `order` object (dishes, meals, spice, mode, total)
    ├── RENDER: reactive DOM sync functions called on every `order` mutation
    ├── PHYSICS/GESTURES: pointer drag ring/table with inertia & snap-to-nearest
    ├── SCROLL ENGINE: IntersectionObserver + CSS var `--p` progress per section
    └── OPTIONAL WEB AUDIO: subtle crisp UI click / foil-seal / bell sound (off by default)
```

---

## 5. What to build first

1. **Start with the shared `order` state + hero turntable.** Once spinning the 5 Snaxsy cravings feels weighty and responsive, everything else snaps into place.
2. **Swap placeholders for real reel photos/cutouts.** Even 5 crisp cutout photos shot on Snaxsy's counter beat generic shapes every time.
3. **Keep text ruthless.** One headline, one hungry line, one price, one CTA per screen.
4. **Test on a mid-range Android phone first.** Jabalpur cafe visitors open Reel links inside Instagram's in-app browser—avoid heavy unoptimized shaders and honor `100svh`.
