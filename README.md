<div align="center">

<img src="assets/snaxsy-logo.jpg" alt="Snaxsy logo — Bite your savage cravings" width="160">

# SNAXSY

### Turn the tray. Stack the crunch. Seal the box.

A 3D-style website showcase for **Snaxsy — Bite Your Savage Cravings** (`@snaxsy_snacks_cafe`, Gwarighat Main Road, Polipather, Jabalpur). Spin a warm illuminated platter ring of signature fast food, drop items onto your wooden cafe table, watch the Savage Burger assemble layer by layer, browse the cafe menu book, pick a late-night combo, and seal your kraft takeaway box.

**[Assets](assets)** &nbsp;·&nbsp; **[Mockup Prompts](screenshots/README.md)** &nbsp;·&nbsp; **[Prompts](prompts.md)** &nbsp;·&nbsp; **[Pseudocode](pseudocode.md)** &nbsp;·&nbsp; **[How we made it](how-we-made.md)**

</div>

---

## Brand Snapshot (Real Outlet Details)

| Field | Detail |
|---|---|
| **Brand** | Snaxsy — *Bite your savage cravings* |
| **Instagram** | [@snaxsy_snacks_cafe](https://www.instagram.com/snaxsy_snacks_cafe/) |
| **Location** | Gwarighat Main Road (near Sam Mall), Bhim Nagar, Polipather, Jabalpur, MP 482008 |
| **Hours** | Daily, 12:30 PM – 1:30 AM (late-night hangout & snack spot) |
| **Phone** | +91 93037 06010 |
| **Brand Palette** | Roasted Cocoa `#2B1408` · Cream `#FFF3D9` · Cheddar Amber `#F29F05` · Awning Maroon `#7C223B` · Walnut Wood `#4A2715` |

---

## What is in here

| File | What you get |
|---|---|
| 🖼️ **[assets](assets)** | Real Snaxsy logo and storefront reference captured from Instagram |
| 🎨 **[screenshots/README.md](screenshots/README.md)** | Ready-to-run image prompts for `01-hero.png`, `02-layers.png`, `03-offers.png` |
| 🧩 **[prompts.md](prompts.md)** | 11 tailored prompts structured for building a **single-file interactive web app** |
| ⚙️ **[pseudocode.md](pseudocode.md)** | Complete state & interaction logic part by part |
| 📖 **[how-we-made.md](how-we-made.md)** | Brand direction, palette, architecture, and build guide |

> **Concept showcase.** Menu prices include approximate delivery/online values and combo offers are demo concepts for showcasing the experience. Nothing is actually ordered or charged.

---

## The visit in one line

<div align="center">

**The logo stamps in** &nbsp;→&nbsp; **Spin the snack ring** &nbsp;→&nbsp; **Build your table** &nbsp;→&nbsp; **Stack the burger** &nbsp;→&nbsp; **Open the menu book** &nbsp;→&nbsp; **Pick a combo** &nbsp;→&nbsp; **Seal the box** &nbsp;→&nbsp; **Swipe the offers**

<table>
<tr>
<td align="center" width="280"><h2>5</h2>signature cravings on the ring</td>
<td align="center" width="280"><h2>4</h2>squad combos</td>
<td align="center" width="280"><h2>5</h2>drop posters</td>
</tr>
</table>

</div>

---

## Take the tour

<img src="assets/snaxsy-storefront.jpg" alt="Snaxsy real storefront on Gwarighat Main Road, Polipather, Jabalpur" width="320">

1. **The ring of cravings.** The Snaxsy logo stamps on cream, lifts into the top bar, and reveals five signature items on a warm glowing turntable: Veg Cheese Burger, Loaded Cheesy Fries, Paneer Pizza (8"), Paneer Popcorn, and Thick Cold Coffee. Drag to spin—the floor tint shifts with every craving. <sub>[prompt 3](prompts.md#3-the-ring-of-cravings) · [logic 2](pseudocode.md#2-turning-the-ring)</sub>
2. **Set your table.** Scroll down and your picked craving flies onto Snaxsy's dark walnut cafe table. Tap sides, fries, sandwiches, or mojitos and watch them land in open spots. Drag the table to rotate it. <sub>[prompt 4](prompts.md#4-set-your-table) · [logic 3](pseudocode.md#3-setting-the-table)</sub>
3. **Layer by layer.** Watch the **Savage Cheese Burger** build itself as you scroll: toasted bun, crispy patty, fiery peri-peri glaze, melted cheddar, crunchy veggies, and sesame crown—ending with a warm press steam burst. <sub>[prompt 5](prompts.md#5-layer-by-layer) · [logic 4](pseudocode.md#4-stacking-the-burger)</sub>
4. **The menu book.** A stitched dark-brown menu binder opens smoothly on scroll. Three chapters: **Savage Bites**, **Cheesy & Crisp**, and **Cold & Fizzy**. Every item syncs live with your cart. <sub>[prompt 6](prompts.md#6-the-menu-book) · [logic 5](pseudocode.md#5-reading-the-menu)</sub>

5. **The combos.** Whole cravings sets for **Solo**, **Duo**, **Squad (4)**, and **House Party (8)**. Point at a card to pull it forward while others step back. <sub>[prompt 7](prompts.md#7-the-combos) · [logic 6](pseudocode.md#6-choosing-a-combo)</sub>
6. **Pack the box.** A paper cafe bill sits beside an open matte-black/kraft takeaway box seen from above. Quantities update items inside live. Tap **"Seal my order"** to close the flaps, wrap the maroon-and-amber tape band, and press the Snaxsy stamp. <sub>[prompt 8](prompts.md#8-pack-the-box) · [logic 7](pseudocode.md#7-packing-the-box)</sub>
7. **The offers.** Five full-screen bold posters—**Midnight**, **College**, **Monsoon**, **Weekend**, and **First Bite**—each with its own saturated mood color, floating garnishes, and stamped discount seal. <sub>[prompt 9](prompts.md#9-the-offers) · [logic 8](pseudocode.md#8-changing-the-offers)</sub>
8. **On a phone.** Every section stacks cleanly for tall screens (food up top, controls in thumb reach below), since most Instagram traffic visits from mobile. <sub>[prompt 11](prompts.md#11-on-a-phone) · [logic 9](pseudocode.md#9-on-every-screen)</sub>

---

## Single-File Architecture (Ready to Build)

All prompts in [prompts.md](prompts.md) are written to build cleanly as a **single-file interactive web app (`index.html`)** with:

- Zero build step required—runs directly in any modern browser or embedded preview
- Inline CSS custom properties mapped to Snaxsy's exact brand tokens
- Lightweight 3D-feel rendering using CSS 3D transforms, layered perspective parallax, SVG food/steam/logo art, and scroll-linked animation (`requestAnimationFrame` + `IntersectionObserver`)
- Optional upgrade path to Three.js CDN + GLB food models or generated photoreal PNG cutouts with transparent backgrounds

<div align="center">

**[Read the prompts →](prompts.md)** &nbsp;·&nbsp; **[View the logic →](pseudocode.md)**

</div>

<sub>Demo concept created for Snaxsy Snacks Cafe (Jabalpur). Prices and promos marked as estimates/demos; brand name and identity belong to `@snaxsy_snacks_cafe`.</sub>
