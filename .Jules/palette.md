# Palette's Journal

## 2024-05-22 - Starting UX Improvements
**Learning:** Initial setup of the journal.
**Action:** Will document critical learnings here.

## 2024-05-23 - Polymorphic Interactive Cards
**Learning:** Interactive cards (like `WorkCard`) implemented as `div`s with `onClick` break accessibility and standard browser behaviors (like middle-click). Making them polymorphic (`a` vs `button`) restores this functionality without breaking the visual design.
**Action:** When creating card components, use a polymorphic pattern to render the correct semantic tag based on props (`href` -> `a`, `onClick` -> `button`).
