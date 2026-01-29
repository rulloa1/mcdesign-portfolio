# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-24 - Semantic Links vs Click Handlers
**Learning:** Found critical accessibility anti-pattern in `WorkCard`: usage of `div` with `onClick` for navigation. This breaks middle-click, SEO, and keyboard navigation.
**Action:** Refactored to polymorphic component rendering semantic `<a>` tags when `href` is present. Always check for semantic alternatives before using click handlers.

## 2024-05-25 - Skip Links for Keyboard Navigation
**Learning:** `Header` components often lack "Skip to Content" links, forcing keyboard users to tab through entire menus. Using `sr-only focus:not-sr-only` is a clean pattern to fix this without visual clutter.
**Action:** Always check for skip links in headers. Ensure `<main>` has a corresponding ID.
