# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-24 - Semantic Links vs Click Handlers
**Learning:** Found critical accessibility anti-pattern in `WorkCard`: usage of `div` with `onClick` for navigation. This breaks middle-click, SEO, and keyboard navigation.
**Action:** Refactored to polymorphic component rendering semantic `<a>` tags when `href` is present. Always check for semantic alternatives before using click handlers.

## 2024-05-25 - Skip to Content Implementation
**Learning:** "Skip to content" is critical for keyboard users but often forgotten. It requires coordination between a global anchor in the Header and an `id` on the main content wrapper of every page.
**Action:** Always ensure a global `<a href="#main-content">` exists and verify that every page layout wraps its primary content in `<main id="main-content">`.
