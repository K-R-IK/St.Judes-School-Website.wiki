# Assets & File Management

## Overview
This page defines how static assets such as images and icons are organized, named, and maintained in the St. Jude’s School Website project. Proper asset management ensures clarity, prevents broken links, and keeps the repository clean and scalable.

## Asset Philosophy
Assets are treated as shared resources:
- They must be reusable where possible
- They must be easy to locate
- They must never be duplicated unnecessarily
- Their usage must remain predictable

Discipline in asset management avoids long-term maintenance issues.

## Asset Directory Structure
All assets are stored inside the dedicated assets folder:

/assets/
images/
icons/


No assets should be placed directly in the root directory.

## Images Directory
The `images` folder is used for:
- Photographs
- Banners
- Page visuals
- Informational graphics

### Image Naming Rules
- Use lowercase letters only
- Use hyphens instead of spaces
- Names must describe the content

**Good examples:**
- `school-building.jpg`
- `annual-day-event.png`
- `classroom-overview.webp`

**Bad examples:**
- `IMG_1234.jpg`
- `finalImage.png`
- `photo new.png`

## Icons Directory
The `icons` folder is reserved for:
- Small symbolic graphics
- Navigation icons
- UI-related visuals

Icons should be simple, lightweight, and reusable.

## File Formats
Preferred formats:
- `.jpg` / `.jpeg` for photographs
- `.png` for transparent images
- `.webp` for optimized modern images
- `.svg` for icons (if applicable)

Avoid large, uncompressed files whenever possible.

## Linking Assets in HTML
All asset links should:
- Use relative paths
- Reference the correct directory
- Avoid hardcoded absolute URLs

Example:
<img src="assets/images/school-building.jpg" alt="School Building">


Accessibility Guidelines

* Every image must include a meaningful alt attribute

* Decorative images may use empty alt text

* Icons used as buttons must be accessible via text or labels

Accessibility is a requirement, not an optional enhancement.


Maintenance Rules

* Do not rename asset files without updating all references

* Remove unused assets periodically

* Replace outdated images rather than adding duplicates

* Keep image quality appropriate for the web


Version Control Practices

* Commit asset changes with clear messages

* Group related asset updates in a single commit

* Avoid committing temporary or test images


Summary

Consistent asset and file management keeps the project organized, efficient, and easy to maintain. Following these rules ensures that assets remain an asset — not a liability.