# Website Structure Overview Documentation


## Overview
This page provides a complete structural overview of the St. Jude’s School Website. It explains how the website is organized, how pages are grouped, and how files are structured to ensure clarity, scalability, and ease of maintenance.


## Design Philosophy
The website follows a traditional, content-first school website structure:
- Clear separation of pages by purpose
- Minimal visual clutter
- Easy navigation for parents, students, and staff
- Consistent layout across all sections

The focus is reliability and readability over unnecessary visual effects.


## High-Level Website Structure
The website is built as a multi-page static site using HTML and CSS.  
Each major section of the website is represented by a dedicated HTML file.

Core sections include:
- Home
- About the School
- Admissions
- Achievements
- Parent Information
- Contact and Notices


## File and Folder Hierarchy
The repository follows a clean and predictable structure:

/index.html
/about.html
/admissions-overview.html
/admissions-process.html
/achievements.html
/parents.html
/contact.html
/css/
common.css
page-specific.css

/assets/
images/
icons/


This structure ensures that content, styling, and assets remain clearly separated.


## Page Responsibilities
Each page has a clearly defined role:

- **index.html**  
  Acts as the primary landing page and entry point.

- **about.html**  
  Provides background information about the school, vision, and values.

- **admissions pages**  
  Explain admission criteria, processes, and forms.

- **achievements.html**  
  Highlights academic and extracurricular achievements.

- **parents.html**  
  Central hub for parent-related information and notices.

- **contact.html**  
  Provides official contact information and location details.


## CSS Structure Overview
The website uses a shared styling strategy:
- **common.css** contains all global styles used across every page.
- Page-specific CSS is used only when a page requires unique styling.

This approach avoids duplication and keeps styling consistent.


## Navigation Structure
Navigation is designed to be simple and predictable:
- A common header is used across all pages
- Navigation links point directly to top-level HTML files
- Quicklinks provide fast access to frequently used sections

Navigation logic is documented separately for clarity.


## Scalability Considerations
The structure allows for:
- Easy addition of new pages
- Minimal changes to existing files
- Future conversion to dynamic frameworks if required

New sections should follow the existing naming and folder conventions.


## Maintenance Guidelines
- Do not mix CSS with HTML unnecessarily
- Keep assets organized in the assets folder
- Update this page whenever a structural change is made
- Avoid renaming files without updating navigation links


## Summary
This structural approach ensures the website remains easy to understand, update, and extend. Maintaining this structure is critical for long-term stability and consistency.

