# Turtle Monitoring: config form cleanup

Status: approved by the user on 2026-12-08. The changes are in `spec.yaml` (uncommitted), but not compiled yet.
Approved rjsf preview (local, untracked): `.claude/tm-rjsf-preview.json`.

## Why
The form put settings in odd places:
- The fetch settings were in the middle of the form, and the report template near the top.
- Legend and scale placement were hidden in a second Advanced box on each map.
- Colours had to be typed as hex codes.

These changes make the form read top to bottom: data first, then what's shown, then map plumbing and the template.

## Decisions
- **No grouper.** Turtle Monitoring stays one dashboard and one report for all beaches; the user decided against adding one.
- **Form order**, set with a top-level `uiSchema.ui:order` override so the workflow steps don't move:
  1. Workflow Details
  2. Data Source
  3. Time Range
  4. Fetch All Events (right after Time Range)
  5. Chart Colors
  6. Nesting Activity
  7. Nesting Activity Over Time
  8. Turtle-Related Events
  9. Base Maps (second last)
  10. Report Template Path (last, still under Advanced)
- **"Nesting" renamed to "Nesting Activity"**, the task-group title. The rjsf overrides were renamed to match.
- **Legend and scale placement are shared by both maps, in Base Maps.**
  - The Base Maps task group reads: Legend Placement (default bottom-left), Scale Bar Placement (default bottom-right), then Advanced (tile layers).
  - Both are `set_string_var` tasks offering the four corners, passed into both `draw_map_curacao` steps. That removes each map's own second Advanced box.
  - Places tried and rejected:
    - inside each map's Advanced box: hidden, and two Advanced boxes per section
    - per map, after Custom Colors
    - per map, above the colormap
- **Custom Colors are colour pickers:** `uiSchema` `items.ui:widget: color` on all three lists (Chart Colors, Nesting Activity, Turtle-Related Events).
  - They stay open lists with the add and bin buttons, because the categories aren't fixed. This is "option B", unlike the named rows in Nests Due Hatching.
  - New rows start black, because that's the native picker's default.
- **Each map section** reads: Colormap, Custom Colors, then one Advanced box (the layer's point settings).

## Known, not addressed
- The custom colours are still given out in the order categories first appear in the data, because of `apply_color_map` with a list. So a category's colour can change between runs. The user was told; it's a separate fix, the same root cause as the Nests Due status colours.
- The local rjsf preview was built with ext-curacao 0.0.9's task registry. That version still shows a `legend_style` field on `draw_map_curacao`, which was dropped from the preview by hand. 0.0.12, which this branch uses, doesn't have that field, so the real compile should match the preview.

## To build
- Recompile with `bash dev/recompile.sh --update` (never `--clobber` alone), then check:
  - the generated rjsf matches `.claude/tm-rjsf-preview.json`
  - `param.yaml` still works with Base Maps now being a task group
- Run the workflow and check both maps use the chosen legend and scale corners.
- Push to PR wildlife-dynamics/curacao-turtle_monitoring#12, branch `zak/nesting-report-updates`. No Claude attribution, explicit `git add` paths, never `.claude/`.

## Build notes (2026-12-08)
- Built on ext-curacao 0.0.14: both maps fit their zoom to the 1280×720 rendered map. 0.0.13's fit showed Bonaire and open sea on the nesting map.
- `param.yaml` sets `map_legend_placement` and `map_scale_bar_placement`, because command-line runs don't fill in form defaults.
