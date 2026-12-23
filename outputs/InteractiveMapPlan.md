# Interactive Map Plan

## Initial agent plan

- **Existing setup:** `assignment7.ipynb` loads root-level `california_housing.csv` as `housing`; it includes `Longitude`, `Latitude`, `HouseAge`, `MedInc`, and `MedHouseVal`. The notebook enables the `ipympl` widget backend. A provided `draw_california(ax)` helper draws `california_boundary.json` and returns a land patch suitable for clipping. Reuse these without adding a mapping package.
- **HOMEWORK CALCULATIONS:** Implement `summarize_cells` in the calculation cell. Apply inclusive `HouseAge` and `MedInc` filters together, then retain coordinates in `[-125,-114) × [32,42.5)`. Compute zero-based indices from origin `(-125, 32)`, group by cell, and return `ix`, `iy`, `n`, and median `MedHouseVal × 100,000` as `median_usd`. Return the same columns for empty results without mutating the input.
- **HOMEWORK INTERFACE:** Initialize map axes with `draw_california`; draw nonempty 0.25-degree cells colored by median USD and clip them to the returned land patch. Keep color normalization at the full-dataset housing-value minimum and maximum, and label the colorbar in USD.
- Add `HouseAge` and `MedInc` range sliders initialized to the full data ranges. Slider callbacks update the existing map, selected-observation count, and selected-cell details without rerunning a cell or resetting pan/zoom.
- Handle map clicks by grid-cell lookup. Show bounds and the current-filter median; clearly report empty cells and out-of-grid clicks. On filter changes, update selected-cell details for the new filtered data or clear stale details. Reset restores full ranges, the full map extent, and a cleared selection. Keep the interface and callback references alive.
- **Focused validation:** Check grid-edge behavior, out-of-domain coordinates, inclusive combined filters, USD conversion, empty selections, and input preservation on a small frame. In the interactive notebook, check slider/count updates, populated/empty/out-of-grid clicks, clipping, fixed color scale, and reset. Restart the kernel and run all cells.

## Review notes

- Keep a single persistent cell collection and colorbar; update its values with masked entries for empty cells. This keeps the color scale fixed and preserves the user's current map view as filters change.
- Validate the numerical `cell_size` input as finite and positive while keeping the interface fixed at the required 0.25 degrees. The grid origin and domain remain fixed.
- Count observations passing both filters within the plotted domain, and recompute a selected cell's details from the current filtered result.

## Implementation summary

- Implemented the calculation helper with fixed-origin grid indices, domain and inclusive filters, USD medians, empty-result schema, and input preservation.
- Added the clipped, fixed-scale heatmap, live range sliders, selected count, cell/outside-grid details, pan/zoom-preserving updates, and reset behavior.
- Saved the default and filtered full-view snapshots as `outputs/map_default.png` and `outputs/map_filtered.png`.

## Checks performed

- Calculation checks on a synthetic frame covered inclusive range endpoints, grid lower edges, excluded upper/domain edges, combined filters, USD medians, empty results, invalid cell size, and unchanged input.
- Interactive smoke checks covered clipping, fixed color limits, filter updates, preserved zoom, populated/empty/outside clicks, and reset.
- Executed all 19 notebook cells successfully and visually inspected both saved snapshots.
- `git diff --check -- assignment7.ipynb` passed.

## Remaining limitations

- The supplied outline is the coarse modern Census boundary documented in the notebook, not historical block-group geometry. Cells represent the rectangular grid and are clipped to that outline.
