# Harley Benton R-458 8-string multiscale: vinyl wrap template

True-to-scale full front vinyl wrap design templates, contour cutline, hardware placement guides, artwork zone map, and a 1:1 A4 paper fit-check template for an 8-string multiscale electric guitar front wrap (no interior hardware cutouts — hardware remains mounted and is trimmed in place).

> These files **contain no photographs**. This project is **not affiliated with Harley Benton or Thomann**; all product names and trademarks belong to their respective owners. Also Note a lot of this was done with the help of AI so think of that what you will

---

## Included Files

- `template/`
  - **`template_guides.psd`** — Layered 300 DPI design template (`3924 x 5737 px`, `332.20 x 485.72 mm` including ruler border) with an empty `ART` layer at the bottom and non-destructive guide overlays above (`20mm_grid_and_rulers`, `5mm_bleed_boundary`, solid `body_outline`, dashed `body_outline_inset` at `-1.5 mm`, dotted `5mm_safe_margin`, and hatched `1.0 mm` hardware guides).
  - **`template_guides.png`** — Flattened 300 DPI reference image of the guide template.
  - **`template_guides.svg`** — Layered 1:1 mm vector version of the guide template.
- `cut/`
  - **`outer_cutline.svg`** — Plotter/cutter outer contour at `body_outline_inset` (`1.5 mm` inside the body edge, `299.60 x 452.84 mm` cut bounds on a `309.60 x 462.84 mm` sheet) with **no hardware holes**.
  - **`hardware_guides.svg`** — `1.0 mm` clearance hardware shapes and labels aligned 1:1 to `outer_cutline.svg` (**guides only — do not cut holes**).
- `print-test/`
  - **`template_1to1_A4.pdf`** — 4-page tiled A4 (`210 x 297 mm`, `2 cols x 2 rows`, `10 mm` overlap) 1:1 scale paper test with crop crosshairs, tile labels (`A1`, `A2`, `B1`, `B2`), and a `100.0 mm` verification scale bar on tile `A1`.
- `docs/`
  - **`zone_map.png`** — Layout map of hero art regions (Zone A), hardware column (Zone B), `6 mm` edge text lanes (Zone C), and free widths around the neck pickup, bridge pickup, bridge, and lower bout.
  - **`wrap_print_spec.md`** — Full dimensions in mm, inches, and 300 DPI pixels for both contour-cut wraps and plain rectangular bleed sheets.

---

## How to Use It

1. **Draw your artwork:** Open `template/template_guides.psd` and place or paint your artwork on the empty **`ART`** layer at the bottom of the layer stack. Keep guide layers visible above it for reference (hide all guide layers before exporting final print art).
2. **Respect safe zones:** Keep focal details (such as eyes, faces, and lettering) clear of the hatched hardware shapes (pickups, 8-saddle bridge, knobs, 3-way switch, jack, strap buttons) and inside the dotted `5 mm` safe margin. See `docs/zone_map.png` for measured clearances.
3. **Export with bleed:** Crop/export your finished artwork to the **`5 mm` bleed boundary box** of about **`312.2 x 465.7 mm`** (`3687 x 5501 px` at `300 DPI`).
4. **Print & trim:**
   - **Contour-cut vinyl:** Use `cut/outer_cutline.svg` (`-1.5 mm` inset, no holes) for the outer kiss-cut, apply the wrap over the body top, and trim cleanly around the mounted hardware in place with a sharp blade.
   - **Rectangular sheet:** Print the `312.2 x 465.7 mm` full-bleed sheet on a plain rectangle (`>= 12.5 x 18.5 in` / `A3+`) and trim both the perimeter and hardware cutouts in place on the guitar.

---

## Accuracy & Paper Test Warning

- **Accuracy note:** These outlines were traced from a straight-on product photograph calibrated to published scale lengths (`692 mm` bass / `650 mm` treble). Scale is approximate (about **`±1%`**) and **has NOT been verified on a real guitar**.
- **Paper test first:** Before ordering any vinyl print, print `print-test/template_1to1_A4.pdf` at **100% (Actual Size — do NOT use Fit-to-Page or Shrink to Printable Area)**, verify the **`100 mm` scale bar** on tile `A1` with a physical ruler, join the 4 pages along the `10 mm` overlap crosshairs, cut out the outline, and test-fit it directly on your guitar.
