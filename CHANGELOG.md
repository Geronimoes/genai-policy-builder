# Changelog

All notable changes to this project are documented here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added
- Standalone repository, extracted from the prototype that was developed in a
  private monorepo. First public release.
- First-run orientation hint, dismissible.
- "How to use this in Canvas" guidance per output tab.
- "Copy formatted" action that places a styled table on the clipboard for
  pasting into Word or the Canvas visual editor.
- Inline table styling (shaded header, thin cell borders) so pasted output is
  legible in Canvas.
- Source link in the footer.

### Notes
- The tool is a single self-contained static HTML file with no build step and
  no external dependencies. Everything runs client-side; nothing is sent to a
  server.

### Earlier development (pre-extraction summary)
- Reason-from-purpose flow towards a GenAI option, with Guided and Quick-fill
  modes; grouped assessment-purpose guidance; plain-language toggle.
- Student-facing output (preview / Markdown / Canvas HTML) plus a private
  reasoning record; Import/Export to a Markdown worksheet with an embedded JSON
  data block.
- Rebaked to the post-meeting FSE documents (June 2026): "transparency" rather
  than "disclosure"; five-column table with a student-facing "Why this applies";
  plain-language policy names (Allowed / Partially allowed / Not allowed).
- Accessibility pass: keyboard-accessible tabs, label associations, screen-reader
  headings, visible focus, reduced-motion support, non-traffic-light option
  colours.

## [2026-06-06]

### Fixed
- First-run hint can now be dismissed (the `.firstrun` display rule was
  overriding the `hidden` attribute; added `[hidden]{display:none !important}`).
- "Copy formatted" output keeps its table styling when pasted into editors that
  strip inline CSS (for example the Canvas visual editor): added legacy
  presentational attributes (border, cellpadding, bgcolor) alongside the inline
  styles.

### Added
- SVG favicon (Lucide bot style), inline as a data URI, no extra request.
