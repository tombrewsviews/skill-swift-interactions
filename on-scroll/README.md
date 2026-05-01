# on-scroll/ — Recipes

Read this index, pick the one matching recipe, then load only that recipe.

| Recipe | Use when |
|---|---|
| `collapse-card-on-scroll.md` | A card or item should shrink (height, scale, opacity) as the user scrolls past it. |
| `parallax-header.md` | A hero image at the top of a scroll should drift slower than the content (or stretch when overscrolled). |
| `sticky-shrink-toolbar.md` | A large title at the top should collapse into a compact title bar as the user scrolls down. |
| `reveal-on-scroll.md` | List items should fade-and-rise into place as they enter the viewport. |
| `scroll-snap-paging.md` | A horizontal scroll should snap to whole pages or aligned items (carousel). |
| `tab-bar-minimize-on-scroll.md` | The system tab bar should minimize while scrolling and restore on idle/scroll-up. |

If none of these match exactly, find the closest one and use its **Common variations** section to adapt. If still no fit, fall back to `references/animation-curves.md`.

## Before you ship any scroll animation

The simulator and Debug builds hide the perf issues that bite TestFlight users. Before claiming the work is done, run `references/performance.md` → "Scroll-perf checklist." The single most common bug: hosting `scrollOffset` `@State` on a parent view that also does work (aggregations, formatters, image decode) — that view's `body` then re-runs at scroll rate and drops frames on real devices.
