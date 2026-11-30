<!-- codex-stop: 01a22d9f-c675-71f0-aa9f-e04ac395ffea -->
- [x] Diagnose the weekly failure | Evidence: the November 23 and 30 builds both received HTTP 503 from the main Gutenberg site's RDF download.
- [ ] Fix the download source and merge the change after PR CI passes.
- [ ] Run the repaired build on main and verify the published index and manifest.

# Repair the weekly Gutenberg index build

## Goal

Restore the weekly build and publication of the index used by QRead.

## State

The [November 23 run](https://github.com/AccessibleApps/gutenberg-index/actions/runs/45196431378) and [November 30 run](https://github.com/AccessibleApps/gutenberg-index/actions/runs/46450515939) failed in the catalog download. Both passed the unit tests first. The catalog URL still returns the main site's HTTP 503 maintenance page.

[PR #3](https://github.com/AccessibleApps/gutenberg-index/pull/3) switched the URL to the foundation's mirror and passed CI. Its [recovery build](https://github.com/AccessibleApps/gutenberg-index/actions/runs/46480604928) was still in the build step after 11 minutes. A separate HTTPS probe received 179,952 of 126,928,584 bytes in 12 seconds.

## Decisions and why

The [foundation notice](https://www.pglaf.org/) confirms the main site is being rebuilt. Project Gutenberg [lists Old Dominion University as an EPUB mirror](https://www.gutenbergnews.org/2025/pg-monthly-newsletter-july-2025/). Its [RDF feed](https://mirror.cs.odu.edu/gutenberg-epub/feeds/) serves an archive with the same size, November 15 Last-Modified timestamp and ETag as the foundation mirror. The ODU endpoint delivered a 1 MiB sample in 0.67 seconds.

## Next step

Switch the builder to the ODU mirror, then verify both published release assets.
