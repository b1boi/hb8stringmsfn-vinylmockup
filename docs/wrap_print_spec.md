# Harley Benton R-458 WH Fanfret — Full Front Wrap Print & Cut Specification

> [!IMPORTANT]
> **Approximate Scale Notice:** All dimensions use a product-photo-calibrated scale (`8.43643 px/mm` / `214.285 ppi`, derived from the published `692 mm` bass / `650 mm` treble scale lengths; accurate to roughly `±1%`, not yet verified on a physical instrument). Measure the guitar body width once on hand and verify physical scale using **`template_1to1_A4.pdf`** before ordering a print.

---

## 1. Full Front Wrap Print & Sheet Dimensions (300 DPI)

Hardware (8-saddle fanfret bridge, both humbuckers, knobs, 3-way selector, output jack, strap buttons) remains mounted on the guitar and is trimmed in place after wrapping — **`outer_cutline.svg` contains NO interior hardware holes**.

| Specification | Millimeters (mm) | Inches (in) | Pixels @ 300 DPI |
| --- | --- | --- | --- |
| **Body outline (`body_outline`, exact)** | `302.20 x 455.72 mm` | `11.90 x 17.94 in` | `3569 x 5383 px` |
| **Body art box (nominal)** | `302.14 x 455.64 mm` | `11.895 x 17.939 in` | `3569 x 5382 px` |
| **Outer cut line (`body_outline_inset`, `-1.5 mm`)** | `299.60 x 452.84 mm` | `11.80 x 17.83 in` | `3539 x 5349 px` |
| **Art bleed bounds (`body_outline + 5 mm` each side)** | `312.20 x 465.72 mm` | `12.29 x 18.34 in` | `3687 x 5501 px` |
| **Custom die-cut sheet (`cut bounds + 5 mm` margin each side)** | **`309.60 x 462.84 mm`** | **`12.19 x 18.22 in`** (`12.189 x 18.222 in`) | `3657 x 5467 px` |
| **Rectangular-sheet alternative (`body + 5 mm` bleed)** | **`312.20 x 465.72 mm`** | **`12.29 x 18.34 in`** (`12.291 x 18.335 in`) | `3687 x 5501 px` |

*(If working strictly from the nominal `302.14 x 455.64 mm` art canvas + `5 mm` bleed on each side, the rectangular bleed canvas is `312.14 x 465.64 mm` / `12.289 x 18.332 in` / `3687 x 5500 px` @ 300 DPI; the `0.06–0.08 mm` difference is < 1 px at 300 DPI.)*

### Print Layout & Ordering Options
1. **Contour-Cut Wrap Sheet (`outer_cutline.svg`):**
   - Print artwork at **`312.20 x 465.72 mm`** (`5 mm` bleed beyond `body_outline` on all sides) or clipped to **`309.60 x 462.84 mm`** (`cut bounds + 5 mm` sheet margin each side, which still extends `3.5 mm` beyond `body_outline` everywhere so zero white margin can show).
   - Kiss-cut outer perimeter using **`outer_cutline.svg`** (`body_outline_inset`, `1.5 mm` inside the top-face edge) with **zero interior cutouts**.
   - Material recommendation: air-egress cast wrap vinyl (gloss or matte clear laminate).
2. **Rectangular-Sheet Alternative (In-Place Trimming):**
   - Print the same full-bleed artwork (**`312.20 x 465.72 mm`**, `12.29 x 18.34 in`, `3687 x 5501 px` @ 300 DPI) on a plain rectangle (`>= 12.5 x 18.5 in` or `A3+` / `13 x 19 in` vinyl sheet).
   - Lay over the guitar top face and trim both the outer `1.5 mm` inset perimeter and around the pickups, bridge, knobs, switch, jack, and strap buttons directly on the guitar using a fresh `#11` / 30° scalpel blade and felt squeegee.

---

## 2. Artwork Design Template & Cut Files

- **`template_guides.psd`** (`3924 x 5737 px` @ `300 DPI`, `332.20 x 485.72 mm` including `15 mm` ruler/bleed border):
  - `ART` (bottom-most empty transparent layer — place full-bleed artwork here)
  - `20mm_grid_and_rulers` (`20 mm` grid + mm rulers anchored `0,0` at `body_outline` top-left)
  - `5mm_bleed_boundary` (`312.20 x 465.72 mm` dashed amber frame)
  - `body_outline (solid)` (solid black top-face edge)
  - `body_outline_inset (dashed)` (dashed red `-1.5 mm` cut edge)
  - `5mm_safe_margin (dotted)` (dotted blue `5.0 mm` safe margin inside `body_outline_inset`)
  - `hardware_cutouts_1.0mm (hatched + labels)` (`1.0 mm` clearance overlays — guides only, not cut)
- **`template_guides.png`** (`3924 x 5737 px` @ `300 DPI`, white-backed reference export)
- **`template_guides.svg`** (vector 1:1 mm layered SVG matching `template_guides.psd`)
- **`outer_cutline.svg`** (`309.60 x 462.84 mm` sheet, closed red contour at `body_outline_inset`, **no hardware holes**)
- **`hardware_guides.svg`** (`309.60 x 462.84 mm` sheet aligned 1:1 with `outer_cutline.svg`, hatched `1.0 mm` hardware guides & labels — **not for cutting**)

---

## 3. Artwork Zone Map (`zone_map.png`) & Clearances

### Zones
- **Zone A — Largest Free Hero Art Area:**
  - Continuous **Bass-Side & Lower-Bout wrap** (left of pickups/bridge wrapping below the bridge up to the tone knob).
  - **Largest inscribed circle (inset clear of 1.0 mm hardware):** **`Ø 96.2 mm`** (`r = 48.1 mm`) centered at `(69.4, 381.9) mm` on the **Lower Bass Bout**, and **`Ø 95.6 mm`** (`r = 47.8 mm`) centered at `(178.2, 435.0) mm` **Below the Bridge**.
  - **Largest `5 mm`-safe circle:** **`Ø 91.6 mm`** (`r = 45.8 mm`) at `(179.5, 432.1) mm` below the bridge (`Ø 91.2 mm` on the lower bass bout).
  - **Max axis-aligned hero rectangles (`5 mm` safe):** **`36.5 x 318.5 mm`** along the bass vertical wing (`41.5 x 327.0 mm` full inset) and **`144.5 x 57.0 mm`** below the bridge (`202.6 x 78.9 mm` full inset up to tone knob).
  - **Secondary Upper-Treble Pocket** (right of pickups, above knobs/switch): up to **`81.9 mm`** wide (`54.0 x 157.0 mm` safe rect), largest circle **`Ø 80.1 mm`** (`Ø 75.8 mm` `5 mm`-safe) at `(255.2, 308.0) mm`.
- **Zone B — Hardware Column (Avoid Hero Focal Art):**
  - Core pickups + 8-saddle bridge column: **`107.3 x 220.9 mm`** (`x = 107.9 .. 215.2 mm`, `y = 183.0 .. 403.9 mm`).
  - Full front hardware bounding zone (including Volume knob, Tone knob, 3-way switch): **`174.0 x 245.9 mm`** (`x = 107.9 .. 281.9 mm`, `y = 183.0 .. 428.9 mm`), plus `output_jack` (`x = 287.8 .. 318.4, y = 420.3 .. 463.1 mm`) and top/bottom strap buttons.
- **Zone C — Text Lanes (`6.0 mm` inside `body_outline_inset`):**
  - **Upper Bass Edge:** **`202.7 mm`** (bass horn tip down outer edge to bass waist `y = 226.8 mm`; **`366.1 mm`** continuing down to max lower-bout width).
  - **Upper Treble Edge:** **`257.0 mm`** (treble horn tip down outer treble edge past the waist to `y = 345.0 mm` above knobs/switch; `47.9 mm` to upper treble waist inflection).
  - **Bottom Edge:** **`272.4 mm`** (lower-left curve `y = 415 mm` around bottom edge stopping clear of output jack at `x = 280 mm`; **`305.3 mm`** from widest left lower bout `y = 382.9 mm` to output jack).

### Free Widths Inside Inset (mm)
| Station (`y` mm) | Inset Body Width | Total Free Width | Breakdown (Bass Left / Gaps / Treble Right) |
| --- | --- | --- | --- |
| **Neck Pickup** (`y = 212.5`) | `214.0 mm` | **`109.7 mm`** | `42.5 mm` bass left + `67.2 mm` treble right |
| **Bridge Pickup** (`y = 300.9`) | `253.7 mm` | **`147.6 mm`** | `65.7 mm` bass left + `81.9 mm` treble right |
| **Bridge** (`y = 364.4`) | `295.7 mm` | **`197.1 mm`** | `94.6 mm` bass left + `26.1 mm` (bridge–vol) + `22.3 mm` (vol–switch) + `54.1 mm` treble right |
| **Lower Bout** (`y = 386.0`) | `299.5 mm` (`302.2 mm` outer) | **`240.7 mm`** | `95.9 mm` bass left + `99.8 mm` (bridge–switch) + `45.0 mm` treble right (`202.6 mm` continuous below bridge at `y = 405 mm`) |

---

## 4. 1:1 Paper Scale Test (`template_1to1_A4.pdf`)

- **Layout:** `2 columns x 2 rows` on ISO A4 (`210 x 297 mm`), `10 mm` shaded overlap bands (`410 x 584 mm` total mosaic), crosshair crop/alignment marks inside overlap seams, tile labels (`A1, A2, B1, B2`), and a **`100.0 mm` scale bar on Tile A1**.
- **Print instructions:** Print all 4 pages at **100% scale (Actual Size / NO "Fit to Page" or "Shrink to Printable Area")**, measure the `100.0 mm` bar on Tile A1 with a metal ruler, trim or overlap along the `10 mm` crosshairs, tape together, and test-fit onto the guitar before cutting vinyl.
