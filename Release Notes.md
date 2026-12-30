# 0.1.5
## Bug fixes
- Find Figure 1 in Cell Press articles even when the thumbnail is missing.
- Use the social preview image when a Science article’s lead image fails to load.

## Convenience improvements
- Exclude “Introducing…” articles by default.

# 0.1.4
## Bug fixes
- Preserve the reading position when the browser is force-quit during slideshow playback.
- Advance the playhead when articles appear or are skipped by filters.
- Keep the article title visible while the share sheet is open.
- Prefer Cell Press graphical abstracts over author portraits.
- Find full-size Cell Press figures through the Figure Viewer.
- Show article details and a “No figures” message when an article has no images.
- Detect consecutive Nature articles without an HTML version while buffering.

## Convenience improvements
- Handle ACS rate limits during article loading.

# 0.1.3
## Bug fixes
- Keep slideshow controls responsive and preserve the countdown after dismissing the share sheet.
- Keep next-page labels clear of publication dates.
- Restore keyword badges alongside article details during slideshow playback.

## Convenience improvements
- Load full-size images for Cell Press articles.

# 0.1.2
## Bug fixes
- Preserve the saved reading position while restoring it at startup.
- Keep the current article selected when pausing on an image placeholder.
- Resume the slideshow when the share sheet closes if it was playing before sharing.
- Continue loading upcoming articles when a Nature article has no figures.
- Prefer full-size Nature figures and fall back to the preview image if the full-size image fails to load.
- Show the next-page notice during manual navigation when two consecutive Nature articles have no HTML version yet.

## Convenience improvements
- Retry failed Nature page checks automatically.

# 0.1.1
## Bug fixes
- Restore Figure 1 previews on the updated Nature pages.
- Restore keyword badges when pausing on an article with a missing figure.
- Save the reading position even when the article’s HTML version is unavailable.

## Convenience improvements
- Clarify when a Nature publication date refers to the accepted manuscript PDF and when the article’s HTML version is still pending.
- Prioritize loading the next slide after navigating backward.
- Skip the initial slideshow interval when starting on an unpublished article.

# 0.1.0
## Main features
- Browse graphical abstracts and article images from ACS, Nature, Cell Press, RSC, Wiley, and Science journal listings.
- Scan articles in a slideshow or navigate by touch or keyboard, and resume from a saved reading position.
- Filter by article type or keyword and highlight keyword matches.
- Open or share HTML and PDF article links and continue through a configurable sequence of journal listings.
