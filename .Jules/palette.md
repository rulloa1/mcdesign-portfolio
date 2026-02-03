# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-24 - Semantic Links vs Click Handlers
**Learning:** Found critical accessibility anti-pattern in `WorkCard`: usage of `div` with `onClick` for navigation. This breaks middle-click, SEO, and keyboard navigation.
**Action:** Refactored to polymorphic component rendering semantic `<a>` tags when `href` is present. Always check for semantic alternatives before using click handlers.

## 2026-02-03 - Keyboard Navigation Barriers
**Learning:** Sticky headers without "Skip to Content" links create massive repetitive tab-stops for keyboard users on every page load.
**Action:** Always implement a visible-on-focus "Skip to Content" link as the first focusable element, targeting `main` with a unique ID.
