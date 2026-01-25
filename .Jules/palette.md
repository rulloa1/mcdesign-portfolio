# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-24 - Semantic Links vs Click Handlers
**Learning:** Found critical accessibility anti-pattern in `WorkCard`: usage of `div` with `onClick` for navigation. This breaks middle-click, SEO, and keyboard navigation.
**Action:** Refactored to polymorphic component rendering semantic `<a>` tags when `href` is present. Always check for semantic alternatives before using click handlers.

## 2024-05-27 - Main Landmarks and Skip Links
**Learning:** The application lacked `main` landmarks and a "Skip to content" mechanism, forcing keyboard users to tab through navigation on every page.
**Action:** Implemented a global "Skip to content" link in `Header` and wrapped primary content in `<main id="main-content">` across all pages. Ensure future pages always include a `main` landmark with this ID.
