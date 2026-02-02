# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-24 - Semantic Links vs Click Handlers
**Learning:** Found critical accessibility anti-pattern in `WorkCard`: usage of `div` with `onClick` for navigation. This breaks middle-click, SEO, and keyboard navigation.
**Action:** Refactored to polymorphic component rendering semantic `<a>` tags when `href` is present. Always check for semantic alternatives before using click handlers.

## 2024-05-24 - Skip Link Pattern
**Learning:** Adding a global "Skip to content" link requires ensuring all pages wrap primary content in `<main id="main-content">`. This was inconsistent across the codebase.
**Action:** When creating new pages, always use `<main id="main-content">` wrapper for the primary content to support keyboard navigation.
