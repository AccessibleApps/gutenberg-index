<!-- codex-stop: 01a22d9f-c675-71f0-aa9f-e04ac395ffea -->
- [x] Diagnose the weekly failure | Evidence: the November 23 and 30 builds both received HTTP 503 from the main Gutenberg site's RDF download.
- [ ] Fix the download source and merge the change after PR CI passes.
- [ ] Run the repaired build on main and verify the published index and manifest.

# Repair the weekly Gutenberg index build

## Goal

Restore the weekly build and publication of the index used by QRead.

## State

The [November 23 run](https://github.com/AccessibleApps/gutenberg-index/actions/runs/45196431378) and [November 30 run](https://github.com/AccessibleApps/gutenberg-index/actions/runs/46450515939) failed in the catalog download. Both passed the unit tests first. The catalog URL still returns the main site's HTTP 503 maintenance page.

## Decisions and why

The [foundation notice](https://www.pglaf.org/) confirms the main site is being rebuilt. Use the foundation's [public RDF mirror](https://gutenberg.pglaf.org/cache/epub/feeds/) for the existing archive. The mirror serves the archive with a November 15 Last-Modified timestamp.

## Next step

Switch the builder to the mirror, then verify CI and run the index build on main.
