HERBORA — FINAL STUDENT PROJECT VERSION

FILES
- index.html: complete app (HTML, CSS and JavaScript, with 20 plant profiles)
- manifest.webmanifest: installable web-app metadata
- sw.js: basic offline cache
- plant-data.json: editable copy of the plant dataset
- README.txt: setup and publishing instructions

RUN LOCALLY
1. Extract HERBORA_Final_Project.zip.
2. Open index.html in a modern browser.
3. Search by common name, scientific name, family or constituent.
4. Filter by family, open plant profiles, read reference links, and save favorites.
5. Favorites are stored locally in the browser on that device.

PUBLISH FREE WITH GITHUB PAGES
1. Create a free GitHub account and a new public repository.
2. Upload index.html, manifest.webmanifest and sw.js (plant-data.json is included as an editable data copy).
3. Open repository Settings > Pages.
4. Under Build and deployment, select Deploy from a branch, choose main and /(root), then Save.
5. Open the published Pages URL. On supported phones, use the browser menu > Add to Home Screen / Install app.

CUSTOMIZATION
- The plant profiles are embedded in the JavaScript data array near the beginning of the script in index.html.
- plant-data.json is a separate reference copy for editing, but changes to it alone do not update the app; edit the embedded array in index.html too.
- No paid services, accounts, server, API key or database are required for this static version.

ACADEMIC / SAFETY LIMITS
- This is an educational prototype, not clinical decision-support software.
- Content is concise and should be checked against the linked monographs and current authoritative references before submission.
- Plant identity, plant part, preparation and concentration matter. Traditional use does not establish efficacy or safety.
- Interaction notes are not exhaustive; "none reported" must never be interpreted as proof of no interaction.
- No diagnosis, prescribing, dosage or treatment recommendations are provided.
