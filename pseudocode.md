# Pseudocode: The Logic of Snaxsy

Simplified logic showing how every interactive section of the **Snaxsy** single-file web app shares one source of truth (`order`). It is written as readable architecture pseudocode—ready to translate directly into vanilla JavaScript inside `index.html`.

**How to read it**
- `DO name(...)` is a reusable action called across sections.
- `WHEN` listens to user input, gestures, or scroll milestones.
- `order` is the single global state shared by all 9 parts.

## Contents

1. [Shared order state](#what-every-part-shares)
2. [From logo awning to snack ring](#1-from-logo-awning-to-snack-ring)
3. [Turning the ring of cravings](#2-turning-the-ring-of-cravings)
4. [Setting the walnut table](#3-setting-the-walnut-table)
5. [Stacking the Savage Burger](#4-stacking-the-savage-burger)
6. [Reading the menu book](#5-reading-the-menu-book)
7. [Choosing a squad combo](#6-choosing-a-squad-combo)
8. [Packing & sealing the box](#7-packing--sealing-the-box)
9. [Swiping the offer posters](#8-swiping-the-offer-posters)
10. [Responsive & Instagram browser rules](#9-on-every-screen)

---

## What every part shares

```text
order
    dishes        map of { dishId: quantity }
    meals         map of { comboId: quantity }
    offers        map of { offerId: quantity }
    spice         "mild" | "classic" | "savage"
    mode          "dine-in" | "takeaway" | "pickup"
    customerName  string
    customerPhone string
    totalCount    derived sum of all quantities
    totalPrice    derived sum of (price * qty) across dishes, meals, offers

DO mutateOrder(type, id, delta)
    update order[type][id] by delta
    IF qty <= 0    delete entry
    recompute totalCount and totalPrice
    emit "order:updated"

WHEN "order:updated" fires
    syncTopBarBadge()
    syncTableItems()          // part 3
    syncMenuBookBadges()      // part 5
    syncBoxAndBill()          // part 7
    showToast("Added / Updated")   // non-blocking, no alert()
```

<sub>Used by all parts, from [1](#1-from-logo-awning-to-snack-ring) to [9](#9-on-every-screen)</sub>

---

## 1. From logo awning to snack ring

```text
DO start()
    IF user prefers reduced motion
        hide curtain immediately
        dock logo in top bar
        showRing("veg-cheese-burger")
        RETURN

    show cream curtain (#FFF3D9)
    animate Snaxsy logo pop + rising steam lines (~1.0s)
    preload hero visuals quietly

    WHEN opening animation ends (or user taps "Skip")
        slide curtain upward like cafe awning
        move logo smoothly to fixed top bar
        set soundEnabled = false
        showRing("veg-cheese-burger")     // part 2
```

<sub>Calls: [2. Turning the ring](#2-turning-the-ring-of-cravings) · Prompt: [2. The opening curtain](prompts.md#2-the-opening-curtain)</sub>

---

## 2. Turning the ring of cravings

```text
ringItems = [
    "veg-cheese-burger",
    "cheesy-fries",
    "paneer-pizza",
    "paneer-popcorn",
    "cold-coffee"
]

DO showRing(dishId)
    targetAngle = indexOf(dishId) * -(360 / 5)
    ease ringRotation to targetAngle
    update hero title, 1-line tagline, price, "Add for ₹X" button
    crossfade floor radial tint to dish.glowColor
    highlight matching bottom pill

WHEN ring is dragged horizontally
    deltaX updates ringRotation continuously with pointer inertia
    preserve vertical page scroll (touch-action: pan-y)
    WHEN pointer released
        snap to nearest item -> showRing(closestDish)

WHEN prev/next arrow or bottom pill is clicked
    showRing(targetDish)

WHEN "Add for ₹X" is clicked
    mutateOrder("dishes", activeDish.id, +1)
```

<sub>Called by: [1](#1-from-logo-awning-to-snack-ring) · Next: [3. Setting the table](#3-setting-the-walnut-table) · Prompt: [3. The ring of cravings](prompts.md#3-the-ring-of-cravings)</sub>

---

## 3. Setting the walnut table

```text
tableSlots = precomputed circular polar coordinates (max 10 visible slots)

WHEN hero ring transitions into #table section (first time)
    seed table with activeDish visual swooping from top into center slot

WHEN "+" clicked beside a dish
    mutateOrder("dishes", dish.id, +1)
    IF dish not currently on table
        pick next free slot in tableSlots
        animate curved flight from list -> table slot
        gently nudge neighboring items for balanced spacing

WHEN "-" clicked beside a dish
    mutateOrder("dishes", dish.id, -1)
    IF quantity drops to 0
        animate dish lifting and fading off table

WHEN table is dragged horizontally
    rotate table platform + all seated items together

WHEN "Order this table" clicked
    smooth scroll to #box               // part 7
```

<sub>Before: [2](#2-turning-the-ring-of-cravings) · Next: [4. Stacking the burger](#4-stacking-the-savage-burger) or [7. Packing the box](#7-packing--sealing-the-box) · Prompt: [4. Set your table](prompts.md#4-set-your-table)</sub>

---

## 4. Stacking the Savage Burger

```text
steps = ["stack", "bun", "patty", "sauce", "cheese", "crunch", "serve"]

WHILE user scrolls inside #layers section
    progress = clamped 0.0 -> 1.0 scroll ratio of section
    activeStep = steps[floor(progress * steps.length)]

    FOR EACH layer IN [baseBun, patty, sauce, cheese, veggies, crownBun]
        IF layer.stepIndex <= currentStepIndex
            interpolate layer toward assembled seat (translateY -> 0)
        ELSE
            float layer high above stack with gentle sine bob

    update giant background serif word = activeStep.word
    update bottom-left caption = activeStep.caption

    IF activeStep == "serve"
        drop crown bun shut
        pulse warm amber highlight + subtle steam puff

WHEN bottom step tab clicked
    smooth scroll to matching progress offset inside #layers
```

<sub>Before: [3](#3-setting-the-walnut-table) · Next: [5. Reading the menu](#5-reading-the-menu-book) · Prompt: [5. Layer by layer](prompts.md#5-layer-by-layer-savage-burger)</sub>

---

## 5. Reading the menu book

```text
chapters = ["savage-bites", "cheesy-crisp", "cold-fizzy"]

WHILE user scrolls into #menu section
    openAngle = map(scrollProgress, 0 -> 1, closed -> 180deg open)
    apply 3D perspective rotateY to left & right leatherette covers

WHEN chapter tab or page arrow clicked
    flip active spread to selected chapter (one page on mobile, two on desktop)

FOR EACH dish on visible spread
    render circular photo/visual, title, description, price
    IF order.dishes[dish.id] > 0
        show "{qty} in order" badge + quick + button
    ELSE
        show "Add" button

WHEN "Add" clicked
    mutateOrder("dishes", dish.id, +1)
```

<sub>Before: [4](#4-stacking-the-savage-burger) · Next: [6. Choosing a combo](#6-choosing-a-squad-combo) · Prompt: [6. The menu book](prompts.md#6-the-menu-book)</sub>

---

## 6. Choosing a squad combo

```text
combos = [solo, duo, squad4, feast8]

FOR EACH combo card
    show overflowing food stack, guest count pill, item list
    show crossed-out individual price + discounted combo price

WHEN pointer hovers/focuses a card (desktop)
    bring focused card forward (scale + translateZ)
    dim sibling cards slightly into cocoa shadow

WHEN "Add Combo" clicked
    mutateOrder("meals", combo.id, +1)
    temporarily flip button text -> "Added ✓" (1.4s)
```

<sub>Before: [5](#5-reading-the-menu-book) · Next: [7. Packing the box](#7-packing--sealing-the-box) · Prompt: [7. The combos](prompts.md#7-the-combos)</sub>

---

## 7. Packing & sealing the box

```text
DO syncBoxAndBill()
    clear bill lines and box visual slots
    IF order.totalCount == 0
        show empty state: "Your Snaxsy box is empty — add cravings above"
        RETURN

    FOR EACH item IN (order.dishes + order.meals + order.offers)
        append bill row with (- qty +) controls and line subtotal
        place matching package token (burger wrap, fries sleeve, pizza box, cup)
            inside open top-down kraft/black box grid

WHEN spice pill or mode toggle clicked
    update order.spice or order.mode
    reflect selection on thermal bill header

WHEN "Seal my order" clicked
    IF order.totalCount == 0
        show inline error message & scroll to quick-add
    ELSE IF customerName is empty
        highlight name field inline & focus it
    ELSE
        animate box flaps folding closed (3D rotateX)
        wrap maroon-and-amber tape band around box
        stamp "SEALED · DEMO" seal onto center of lid
        stamp bill with demo notice + real phone (+91 93037 06010)
        optional: play subtle crisp foil/stamp sound IF soundEnabled

WHEN "Start a new order" clicked
    reset order state completely
    re-open box flaps & clear stamps
```

<sub>Called from: [3](#3-setting-the-walnut-table) & top bar · Next: [8. Changing the offers](#8-swiping-the-offer-posters) · Prompt: [8. Pack the box](prompts.md#8-pack-the-box)</sub>

---

## 8. Swiping the offer posters

```text
offers = ["midnight", "college", "monsoon", "weekend", "first-bite"]

DO showOffer(offerId)
    slide active poster in with smooth directional transform
    set backdrop color = offer.bgHex
    render giant background word (e.g., "Midnight")
    float hero combo + scattered garnishes with subtle parallax
    stamp amber discount seal = offer.newPrice
    cross out offer.oldPrice beside "Add for ₹{newPrice}" button
    highlight matching bottom offer tab

WHEN poster swiped left/right OR arrow key pressed OR tab tapped
    showOffer(targetOffer)

WHEN "Add for ₹{newPrice}" clicked
    mutateOrder("offers", activeOffer.id, +1)
```

<sub>Before: [7](#7-packing--sealing-the-box) · Footer: [10. The last screen](prompts.md#10-the-last-screen-real-outlet-footer) · Prompt: [9. The offers](prompts.md#9-the-offers)</sub>

---

## 9. On every screen

```text
IF viewport.width <= 768px (phone / Instagram in-app browser)
    use height: 100svh per full-screen section
    stack food stage above copy & controls (thumb zone at bottom)
    show single-page menu book spread
    turn combos row into horizontal scroll-snap carousel
    keep all interactive touch targets >= 44px
ELSE
    split food stage & copy side by side
    show open 2-page menu book spread + 4-up combo cards

IF device detects low frame budget
    reduce blur filters & particle count, keep gesture snapping smooth

IF window prefers-reduced-motion: reduce
    skip long curtain/scroll interpolations
    render final legible states cleanly
```

<sub>Governs layout across all sections · Prompt: [11. On a phone](prompts.md#11-on-a-phone-instagram-browser-ready)</sub>
