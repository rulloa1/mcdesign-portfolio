# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-24 - Semantic Links vs Click Handlers
**Learning:** Found critical accessibility anti-pattern in `WorkCard`: usage of `div` with `onClick` for navigation. This breaks middle-click, SEO, and keyboard navigation.
**Action:** Refactored to polymorphic component rendering semantic `<a>` tags when `href` is present. Always check for semantic alternatives before using click handlers.

## 2024-05-25 - Skip to Content Implementation
**Learning:** Single Page Applications often miss "Skip to content" links. Proper implementation requires a visible-on-focus link at the top of the DOM and a corresponding `id="main-content"` on the primary content wrapper.
**Action:** Implemented Skip Link in Header and updated all page layouts to include `<main id="main-content">`. Verified with keyboard navigation.
