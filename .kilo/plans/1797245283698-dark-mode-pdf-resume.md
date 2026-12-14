# Dark Mode Toggle + PDF Resume Link Plan

## Goal
Add dark mode toggle (OS default + manual override with localStorage persistence) and link to existing PDF resume file.

## Changes

### 1. Dark Mode Toggle
- Add toggle button in hero section (near pill/badge)
- JavaScript to:
  - Detect OS preference (`prefers-color-scheme`)
  - Check localStorage for saved preference
  - Apply `data-theme="dark"` to `:root` 
  - Save user choice to localStorage
  - Update button icon/label state

### 2. PDF Resume Link
- Add "Download Resume" button in hero-links (next to Email/LinkedIn)
- Add same link in contact section
- User will provide `resume.pdf` file in repo root
- Button opens PDF in new tab (or downloads via `download` attribute)

## Files to Modify
- `index.html` - Add toggle button, PDF links, inline script

## Implementation Order
1. Add PDF resume file to repo root (user provides)
2. Add toggle button HTML in hero
3. Add PDF link buttons in hero-links and contact
4. Add dark mode JavaScript module
5. Test both features

## Validation
- Dark mode persists across reloads
- OS preference respected on first visit
- PDF opens/downloads correctly
- No layout shift on toggle
- Works in all modern browsers