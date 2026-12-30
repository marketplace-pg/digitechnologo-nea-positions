# Digitechnologo Employee Profile Website Kit

## Contents
- `index.html` — searchable position directory and category cards.
- `profiles/` — individual profile pages; each position has a stable URL.
- `data/positions.json` — source position data extracted from the approved planning registry.
- `assets/style.css` — responsive styling.
- `employee_registry_template.csv` — blank employee information template.
- `pdf-linking-guide.md` — instructions for linking PDF registry entries to profiles.

## Important
This kit currently contains position profiles, not verified employee records. No employee names or personal information have been invented. Add employee information only after appointment and HR verification. Do not publish confidential personal information.

## Local preview
Open `index.html` in a modern browser. The site uses local files and requires no external libraries or internet connection.

## Publishing
Upload the complete folder contents to a static hosting provider or your approved web host. Preserve the `profiles/`, `assets/`, and `data/` folders. Configure HTTPS, backups, domain/DNS and any required access controls.

## Updating employee details
Edit the relevant `profiles/<position-slug>.html` page. Replace the pending placeholders only with information authorised for publication. Keep a restricted HR master record separately. Update the employee ID and profile verification date. The position directory remains searchable by position and role details.

## Security
This is a static public website. It has no administrator login, database, audit trail or server-side permissions. Do not upload confidential HR records or identity documents. For controlled employee editing, integrate a secure backend/CMS with role-based access and audit logs before go-live.


## Employee photograph and caption spaces
Every position profile now contains a reserved employee photograph area and blank fields for the employee display name, professional caption/short biography and employee ID where approved. Insert only verified information that is authorised for publication. Place approved web-sized photographs in `assets/employees/` and use a unique, non-sensitive filename. Do not add sensitive HR information to this static website.

## Complete HTML page navigation
Use `site-map.html` to access every HTML page in the website, including the homepage and all 178 unique position profile pages. The original position data contains 182 records, with four repeated slugs preserved. Every HTML page includes navigation back to `index.html` and the full page map. Preserve the relative folder structure when deploying.

## ChatGPT project instructions
Read `CHATGPT_EXECUTION_INSTRUCTIONS.md` before asking ChatGPT to maintain, redesign, expand or update this website. It contains the mandatory content-preservation, employee-data, navigation, security and validation rules for future work.
