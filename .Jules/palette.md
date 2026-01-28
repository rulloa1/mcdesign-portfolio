# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-24 - Semantic Links vs Click Handlers
**Learning:** Found critical accessibility anti-pattern in `WorkCard`: usage of `div` with `onClick` for navigation. This breaks middle-click, SEO, and keyboard navigation.
**Action:** Refactored to polymorphic component rendering semantic `<a>` tags when `href` is present. Always check for semantic alternatives before using click handlers.

## 2024-05-24 - Semantic Main & Skip Links
**Learning:** Found that pages were using generic `div` wrappers for primary content, preventing the implementation of a global "Skip to Content" mechanism.
**Action:** Enforce the use of `<main id="main-content">` for the primary content wrapper on all pages to support keyboard navigation.
