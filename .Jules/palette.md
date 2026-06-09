# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-24 - Semantic Links vs Click Handlers
**Learning:** Found critical accessibility anti-pattern in `WorkCard`: usage of `div` with `onClick` for navigation. This breaks middle-click, SEO, and keyboard navigation.
**Action:** Refactored to polymorphic component rendering semantic `<a>` tags when `href` is present. Always check for semantic alternatives before using click handlers.

## 2026-01-27 - Skip Links and Content Structure
**Learning:** Skip links require a consistent `id="main-content"` on the primary content area across all pages. Retrofitting this requires checking every page layout, not just the header.
**Action:** Always verify that `<main>` tags exist and have the correct ID when implementing skip navigation.
