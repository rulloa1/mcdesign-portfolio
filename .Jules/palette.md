# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-22 - Skip to Content & Semantic HTML
**Learning:** The application lacked a "Skip to content" link, forcing keyboard users to tab through all navigation items on every page load. Additionally, pages inconsistently used `<div>` instead of `<main>` for primary content, making landmarks unavailable for screen readers.
**Action:** When adding accessibility features like skip links, ensure the target element (`<main id="main-content">`) exists on *every* page template (including dynamic routes) to prevent broken anchors.
