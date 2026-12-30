# PDF registry linking guide

Each position profile has a permanent relative path, for example:

`profiles/chief-executive-officer-ceo.html`

To link a person's name in the PDF registry:
1. Confirm the employee has been appointed and the public profile is approved.
2. Open the relevant profile page and confirm the employee identity and details.
3. In the Word registry, select the employee's displayed name.
4. Insert a hyperlink to the deployed profile URL, e.g. `https://YOUR-DOMAIN/profiles/chief-executive-officer-ceo.html`.
5. Export the Word document to PDF with hyperlinks enabled.
6. Test every PDF link on desktop and mobile.

If one position has multiple employees, create a separate profile page for each employee using a unique employee-ID slug, and link the employee name to that page. Do not use one shared position URL as if it identified multiple people.

This kit currently creates one position profile per registry position. It does not create named employee profiles because no verified employee names or appointment details were supplied.


## Complete website page map
Open `site-map.html` to find the direct link for every HTML page, including `index.html` and all position profiles. Confirm that the intended employee's approved profile page is the target before exporting the PDF.


## Repeated source position slugs
The current source position data contains 182 records and 178 unique profile URLs because four position records repeat an existing slug. The site map lists every distinct HTML file. If the repeated records are intended to represent separate employees or separate posts, confirm this with the registry owner and create unique employee-specific pages before linking names in the PDF.
