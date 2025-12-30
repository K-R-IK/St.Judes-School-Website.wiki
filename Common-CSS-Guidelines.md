# Common CSS Guidelines

## Overview
This page defines the rules and best practices for using the shared common CSS file in the St. Jude’s School Website project. The common CSS ensures visual consistency, reduces duplication, and simplifies long-term maintenance across all pages.

## Purpose of Common CSS
The common CSS file exists to:
- Maintain a consistent look and feel across the website
- Avoid repeating the same styles in multiple files
- Centralize global layout and typography decisions
- Make updates faster and less error-prone

Any style used on more than one page belongs in common CSS.

## What Goes Into Common CSS
The following elements must be defined only in the common CSS file:

- Body styling (font, background, base colors)
- Header and footer layout
- Navigation styling
- Section containers and common layouts
- Shared buttons and links
- Grid and flex-based reusable layouts
- Global spacing and alignment rules

These styles are considered **global** and should not be duplicated elsewhere.

## What Does NOT Go Into Common CSS
The following should never be added to common CSS:

- Styles used by only one page
- One-off visual tweaks
- Experimental or temporary styles
- Inline CSS
- Page-specific animations or effects

If a style applies to only one page, it belongs in a page-specific CSS file.

## Common CSS File Location
The common CSS file is stored in:
/css/common.css


Every HTML page must link to this file before any page-specific CSS.

## CSS Linking Order (Important)
The correct order inside every HTML file is:

1. common.css  
2. page-specific CSS (if required)

This ensures:
- Global styles load first
- Page-specific styles override safely when needed

Incorrect ordering may cause unexpected styling issues.

## Naming Conventions
To keep the CSS readable and scalable:

- Use clear, descriptive class names
- Avoid vague names like `.box`, `.style1`, `.test`
- Prefer semantic naming aligned with content purpose

Example:
- `.nav-grid`
- `.quick-links`
- `.school-info`
- `.background-container`

Consistency matters more than creativity.

## Reusability Principle
Before adding a new style, always ask:
- Can this be reused on another page?
- Does something similar already exist in common CSS?

If yes, reuse or extend existing styles instead of creating duplicates.

## Maintenance Rules
- Do not remove styles without checking all pages
- Document major CSS changes in the Wiki
- Keep formatting clean and readable
- Group related styles logically
- Comment complex sections where necessary

Common CSS is a shared asset — changes affect the entire website.

## Best Practices
- Keep common CSS stable
- Avoid frequent unnecessary edits
- Test changes across multiple pages
- Maintain backward compatibility where possible

Stability is more important than visual experimentation.

## Summary
The common CSS file is the foundation of the website’s visual identity. Following these guidelines ensures consistency, reduces bugs, and keeps the project maintainable as it grows.


