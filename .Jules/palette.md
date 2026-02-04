# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-24 - Semantic Links vs Click Handlers
**Learning:** Found critical accessibility anti-pattern in `WorkCard`: usage of `div` with `onClick` for navigation. This breaks middle-click, SEO, and keyboard navigation.
**Action:** Refactored to polymorphic component rendering semantic `<a>` tags when `href` is present. Always check for semantic alternatives before using click handlers.

## 2024-05-24 - Skip to Content Pattern
**Learning:** Implemented global "Skip to Content" link in `Header` targeting `#main-content`. Found that multiple pages manually implemented layout without a shared wrapper, requiring individual updates to add `id="main-content"` to their main containers.
**Action:** When adding global navigation features, check if pages share a layout. If not, ensure the target ID is added to all page templates.
