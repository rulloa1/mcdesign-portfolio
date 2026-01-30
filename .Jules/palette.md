# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-24 - Semantic Links vs Click Handlers
**Learning:** Found critical accessibility anti-pattern in `WorkCard`: usage of `div` with `onClick` for navigation. This breaks middle-click, SEO, and keyboard navigation.
**Action:** Refactored to polymorphic component rendering semantic `<a>` tags when `href` is present. Always check for semantic alternatives before using click handlers.

## 2025-02-26 - Accessibility Landmarks
**Learning:** Found that pages were missing consistent `main` landmarks and IDs, preventing the implementation of a functional "Skip to Content" link.
**Action:** Enforced `<main id="main-content">` wrapper on all page templates to support global skip links and improve semantic structure.
