# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-24 - Semantic Links vs Click Handlers
**Learning:** Found critical accessibility anti-pattern in `WorkCard`: usage of `div` with `onClick` for navigation. This breaks middle-click, SEO, and keyboard navigation.
**Action:** Refactored to polymorphic component rendering semantic `<a>` tags when `href` is present. Always check for semantic alternatives before using click handlers.

## 2024-05-24 - Missing Main Landmark
**Learning:** Multiple pages lacked a semantic `<main>` element, which breaks "Skip to Content" functionality and screen reader landmark navigation.
**Action:** Ensure every page layout wraps its primary content in `<main id="main-content">` to support the global skip link.
