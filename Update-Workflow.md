# Update Workflow

## Overview
This page defines the standard workflow for updating the St. Jude’s School Website. It ensures that all changes remain organized, traceable, and consistent across the codebase and documentation.

The workflow prioritizes clarity, stability, and long-term maintainability.

## Guiding Principles
All updates must follow these principles:
- Make intentional changes, not impulsive edits
- Keep global and local changes clearly separated
- Update documentation alongside code changes
- Maintain consistency across pages

Process discipline is more important than speed.

## When to Update HTML
HTML files should be updated when:
- Content needs to be added, removed, or corrected
- New pages are introduced
- Structural changes are required
- Navigation links are modified

Rules:
- Keep markup clean and readable
- Avoid inline styling
- Follow existing layout patterns

## When to Update Common CSS
The common CSS file should be updated only when:
- A style is used across multiple pages
- A global layout or typography change is required
- A reusable component is introduced

Rules:
- Never add page-specific styles to common CSS
- Test changes across all pages
- Document significant changes in the Wiki

Common CSS changes affect the entire website and must be handled carefully.

## When to Use Page-Specific CSS
Page-specific CSS should be used when:
- A page requires unique layout adjustments
- A visual element is exclusive to one page
- Experimentation is limited to a single section

Rules:
- Link page-specific CSS after common CSS
- Keep styles minimal and scoped
- Avoid duplication of global styles

## Documentation Update Policy
Documentation must be updated when:
- A new page is added
- File or folder structure changes
- Navigation is modified
- Styling rules are updated
- Asset management rules change

Documentation is part of the codebase, not an afterthought.

## Commit Message Guidelines
Every commit should:
- Be concise and descriptive
- Reflect the actual change made
- Avoid vague wording

Good examples:
- `Updated admissions process content`
- `Refactored common CSS layout styles`
- `Added parent information page`

Bad examples:
- `fix`
- `changes`
- `update`

Clear commit messages save time and prevent confusion.

## Testing Before Commit
Before committing:
- Check all navigation links
- Verify page layout consistency
- Confirm assets load correctly
- Review changes on different screen sizes if possible

Never commit untested changes.

## Change Tracking
For significant updates:
- Document the change in the relevant Wiki page
- Update multiple pages if responsibilities shift
- Keep historical decisions visible

Transparency ensures future maintainability.

## Summary
Following this update workflow ensures that changes remain controlled, understandable, and sustainable. Consistency in process protects the project from fragmentation as it grows.

