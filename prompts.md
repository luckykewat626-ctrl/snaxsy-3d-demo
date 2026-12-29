# Prompts: Building the Snaxsy 3D-Style Website

11 ready-to-use prompts tailored specifically to **Snaxsy — Bite Your Savage Cravings** (`@snaxsy_snacks_cafe`, Gwarighat Main Road, Polipather, Jabalpur). Every prompt assumes a **single-file interactive web app (`index.html`)** with zero build steps so it runs smoothly even inside mobile Instagram in-app browsers.

**Tips**
- Run **Prompt 1** to lock the architecture, then add or refine **Prompts 2–11** one section at a time.
- Feed your AI tool real photos from `@snaxsy_snacks_cafe`, the logo/storefront in [assets](assets), or generated mockups from [screenshots/README.md](screenshots/README.md).
- Keep the shared `order` state untouched when editing individual sections.

## Contents

| # | Prompt |
|---|---|
| 1 | [The idea & architecture in one prompt](#1-the-idea--architecture-in-one-prompt) |
| 2 | [The opening curtain](#2-the-opening-curtain) |
| 3 | [The ring of cravings](#3-the-ring-of-cravings) |
| 4 | [Set your table](#4-set-your-table) |
| 5 | [Layer by layer (Savage Burger)](#5-layer-by-layer-savage-burger) |
| 6 | [The menu book](#6-the-menu-book) |
| 7 | [The combos](#7-the-combos) |
| 8 | [Pack the box](#8-pack-the-box) |
| 9 | [The offers](#9-the-offers) |
| 10 | [The last screen (real outlet footer)](#10-the-last-screen-real-outlet-footer) |
| 11 | [On a phone (Instagram browser ready)](#11-on-a-phone-instagram-browser-ready) |

---

## 1. The idea & architecture in one prompt

```text
Build a single-file interactive HTML/CSS/JS web app (`index.html`, no build step) for "Snaxsy — Bite your savage cravings" (@snaxsy_snacks_cafe), a late-night fast-food cafe near Sam Mall, Gwarighat Main Road, Polipather, Jabalpur (open daily 12:30 PM – 1:30 AM, phone +91 93037 06010).

Design mood: calm roasted cocoa background (#241108) with subtle dark walnut wood-slat texture (#3D1F10), cream typography (#FFF3D9), cheddar amber highlights (#F29F05), and deep awning maroon (#7C223B). Use bold rounded display headings and crisp tabular-nums UI text.

Structure the site as 8 full-viewport interactive sections sharing ONE single `order` state (dishes, combos, spiceLevel, orderMode, total):
1. Opening awning curtain with logo animation
2. Draggable 3D-perspective turntable ring with 5 signature Snaxsy cravings
3. Interactive round walnut table where added items fly onto open slots
4. Scroll-driven exploded layer builder for the Savage Cheese Burger
5. Opening dark-brown leatherette menu book with 3 chapters synced to cart
6. 4 squad combo cards with hover depth and one-tap add
7. Top-down open kraft/black takeaway box synced with a live thermal bill & seal animation
8. 5 swipeable full-screen offer posters + glowing late-night footer with real address, hours & phone

No alert()/confirm()/prompt() popups—use clean in-page toasts. Mark ordering clearly as a demo preview. Include prefers-reduced-motion support.
```

---

## 2. The opening curtain

```text
Start on a warm cream screen (#FFF3D9) with only the Snaxsy identity in the center: chunky espresso-outlined "Snaxsy" wordmark flanked by stylized burger, fries, and cold coffee silhouettes, plus the amber line "Bite your savage cravings".
Animate the mark in with a crisp elastic pop and rising steam/sparkle lines in under 1.2 seconds so visitors never feel blocked.
Then slide the cream curtain upward like Snaxsy's maroon cafe awning lifting open, revealing the glowing dark-wood turntable behind it.
Shrink and dock the Snaxsy logo into the fixed top navigation bar, alongside links (Your Table, Menu, Combos, Offers), a mute/sound button (default off), and a live order badge showing item count and ₹ total.
```

---

## 3. The ring of cravings

```text
In the hero section (100svh), build a heavy circular brass-and-amber platter ring arranged in 3D CSS perspective over dark walnut wood with subtle slatted cafe shadows.
Place 5 signature Snaxsy items evenly around the ring:
1. Veg Cheese Burger — ₹90 (amber cheddar floor glow)
2. Cheesy Loaded Fries — ₹149 (golden yellow glow)
3. Paneer Pizza 8" — ₹190 (oven crimson glow)
4. Peri Peri Paneer Popcorn — ₹169 (smoky chili-orange glow)
5. Signature Cold Coffee — ₹119 (chilled mocha glow)

Let the visitor drag left/right with pointer inertia, click prev/next circular buttons, or tap the dish label pills at the bottom left. Snap cleanly to the nearest dish.
As each item rotates to the front, update the giant display heading, short hungry 1-line description, "Add for ₹X" cream ticket button, and smoothly crossfade the radial floor tint beneath the platter.
```

---

## 4. Set your table

```text
Make section 2 feel like Snaxsy's cozy wooden counter. Display a round dark-walnut table seen at an isometric angle, with subtle depth shadows and a draggable rotate handle so users can spin the full table.
Start with the dish selected from the hero ring already resting on the table.
Beside the table (or below on mobile), show a compact quick-add menu list with +/- controls for burgers, Veg Grilled Sandwich, Peri Peri Fries, Cheesy Fries, Paneer Popcorn, Cold Coffee, Hot Coffee, Iced Tea, and Blue Ocean Mojito.
Every time a dish is added from zero, animate a parabolic flight path onto its own free seat on the table and subtly rebalance spacing. Removing its last unit animates it off.
Display live dish count, ₹ total, and a single bold "Order this table" button that scrolls straight to the Pack the Box section.
```

---

## 5. Layer by layer (Savage Burger)

```text
Create a scroll-linked exploded 3D-stack breakdown of Snaxsy's Veg Cheese / Savage Burger inside a calm dark cocoa stage (#241108) with warm overhead rim light.
Define 7 sequential steps mapped to scroll progress and clickable bottom step tabs:
- Stack (all layers suspended in dramatic explosion)
- Bun (toasted golden sesame base)
- Patty (crispy spiced veg & herb paneer patty)
- Sauce (fiery peri-peri & smoky mayo drizzle)
- Cheese (glossy melting cheddar blanket)
- Crunch (crisp lettuce, tomato slice, onion rings, jalapeños)
- Serve (crown bun drops shut with subtle warm steam & amber highlight glow)

Behind the floating layers, render one giant cream serif background word matching the active step (e.g., "Cheese", "Crunch", "Serve"), plus one short appetizing caption in the bottom-left corner. Clicking any step tab smoothly scrolls to that progress point.
```

---

## 6. The menu book

```text
Build a stitched dark espresso leatherette menu book with gold-embossed "SNAXSY" branding on the cover.
As the visitor scrolls into the section, animate the left and right covers opening smoothly in 3D perspective (and closing slightly when scrolling back out).
On warm cream paper spreads (#FFF3D9), organize Snaxsy's real fast-food style menu into 3 switchable chapters:
1. Savage Bites — Veg Cheese Burger (₹90), Veg Paneer Burger (₹90), Veg Grilled Sandwich (₹110), Paneer Tikka Sandwich (₹140)
2. Cheesy & Crisp — Paneer Pizza 8" (₹190), Tomato Pizza 8" (₹150), Peri Peri Fries (₹120), Cheesy Fries (₹149), Paneer Popcorn (₹169)
3. Cold & Fizzy — Cold Coffee (₹119), Hot Coffee (₹89), Iced Tea (₹99), Blue Ocean Mojito (₹119)

Each row shows a circular food visual, name, short note, price, and an "Add" button that flips live to "X in order" with a quick increment badge synced to the shared `order` state.
```

---

## 7. The combos

```text
Display 4 whole-meal combo cards side by side in cream kraft styling with a torn-ticket accent edge and food visuals peeking slightly above the top border:
- Solo Bite (1 person) — Veg Cheese Burger + Peri Peri Fries + Iced Tea (₹309 -> ₹249)
- Cafe Duo (2 people) — Cheesy Fries + 2 Veg Burgers + 2 Cold Coffees (₹567 -> ₹449)
- Gwarighat Squad (4 people) — Paneer Pizza 8" + Paneer Popcorn + Cheesy Fries + 4 Mojitos (₹984 -> ₹769)
- Late-Night Feast (8 people) — 2 Pizzas + 4 Burgers + 2 Loaded Fries + 2 Paneer Popcorn + 4 Cold Coffees (₹1854 -> ₹1449)

When hovering/focusing a card, pull it forward in 3D scale/translateZ and subtly dim the neighboring cards into cocoa shadow. Show crossed-out individual price beside the combo price, plus a one-tap "Add Combo" button that flips immediately to "Added ✓" with a subtle toast.
```

---

## 8. Pack the box

```text
Create a split stage pairing a realistic thermal-paper cafe bill (left) with a top-down open matte-black & kraft takeaway box (right).
Every dish and combo in the shared `order` state renders inside the box as distinct packed slots (burger wrapper, fries carton, pizza sleeve, sealed coffee cup) AND as editable line items on the bill.
Add spice level pills (Mild / Classic / Savage) and mode toggle (Dine-in Table / Takeaway / Late-Night Pickup). Changing any quantity updates the box contents, subtotal, taxes/demo note, and top-bar badge instantaneously.
Include a customer name + optional phone input with inline validation. On clicking "Seal my order":
1. Fold the box flaps shut in 3D CSS
2. Wrap a maroon-and-amber tape band vertically across the box
3. Stamp a gold circular "SEALED · DEMO" wax/ink badge
4. Stamp the bill with a friendly notice: "Demo only — nothing was charged. Order live via +91 93037 06010 or Swiggy."
Provide a "Start a new order" button to reset cleanly.
```

---

## 9. The offers

```text
Build 5 full-screen swipeable promo posters where each offer gets its own rich saturated backdrop, massive cream/gold background mood word, centered floating hero food composition, scattered garnishes (fries, ice cubes, chili flakes, mint, lemon slice), and a stamped circular amber seal with the new price beside a crossed-out old price:
1. Midnight — Deep Awning Maroon (#7C223B) · Cheesy Fries + Cold Coffee · ₹268 -> ₹199
2. College — Cheddar Amber (#C97006) · Burger + Peri Peri Fries + Iced Tea · ₹309 -> ₹229
3. Monsoon — Deep Monsoon Teal (#0F5257) · Hot Coffee + Veg Grilled Sandwich · ₹199 -> ₹149
4. Weekend — Espresso Gold (#3D1F10) · Paneer Pizza 8" + Paneer Popcorn · ₹359 -> ₹279
5. First Bite — Berry Crimson (#8F1D36) · Classic Burger + Cold Coffee · ₹209 -> ₹149

Support touch swipe left/right, keyboard arrow keys, and clean bottom tab selectors (Midnight · College · Monsoon · Weekend · First Bite). Tapping "Add for ₹X" adds that offer directly into the shared `order` state at its promo price.
```

---

## 10. The last screen (real outlet footer)

```text
Close the experience back at Snaxsy's warm night counter: deep dark roasted cocoa filled with a gently breathing amber hanging-bulb glow and subtle wooden vertical slat texture.
Center the Snaxsy logo glowing softly like the real illuminated shopfront sign near Sam Mall.
Keep copy tight and authentic:
- "Bite your savage cravings"
- Gwarighat Main Road, near Sam Mall, Bhim Nagar, Polipather, Jabalpur, MP 482008
- Open Daily: 12:30 PM – 1:30 AM
- Call: +91 93037 06010 (`tel:+919303706010`)
- Instagram: @snaxsy_snacks_cafe
- One bold amber button: "Build Your Order" (scrolls back to #table or #box)
Include a subtle bottom line noting that this is an interactive concept showcase.
```

---

## 11. On a phone (Instagram browser ready)

```text
Ensure the entire single-file web app feels native on tall mobile screens (360px–430px wide), especially inside Instagram's in-app browser:
- Use `100svh` (never rigid `100vh`) so mobile address bars never clip content.
- Stack every section vertically: interactive food stage on top (~50–55%), heading + controls comfortably in thumb reach below.
- Make the menu book display one clean single page at a time with Previous/Next chapter tabs.
- Make combos horizontally scrollable with `scroll-snap-type: x mandatory` and smooth peeking edges.
- Use `touch-action: pan-y` on draggable rings/tables so vertical page scrolling never gets trapped.
- Keep every button >= 44px tall, guard against `prefers-reduced-motion` (skip long animations, show finished states cleanly), and keep zero external heavy dependencies required to render.
```
