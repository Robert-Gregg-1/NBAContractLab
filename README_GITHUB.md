# NBA Contract Lab — Part V, P5.01

Prepared November 29, 2026. Pricing model remains P4.25. Part IV stays archived at P4.31; all new responsive work and verification belong to Part V. No Notion page edits or new Part V journal text were produced.

Replace the GitHub Pages publishing directory's index.html with this complete file. It contains the app, data and styling. Other source files are provided for the editable handoff and do not have to be uploaded separately to run the website. Preserve unrelated repository files, especially any CNAME. No remote commit or deployment was performed here.

Desktop: the contract table uses automatic column sizing and fits the panel without a forced minimum width. The tuner and breakdown stack below 1280px so a narrower laptop window has enough room; wider screens retain their two-panel layout. Mobile up to 767px keeps the wide table and sideways swipe within the table panel. Headers, seasons, full dollar values, total, AAV and X yrs remain together. No horizontal scrollbar was merely hidden to mask clipped content.

Open index.html locally for review. After publishing, use Export Contract and confirm the filename ends in P5_01.json; interfaceRevision inside the JSON is P5.01. Then check portrait mobile and desktop at the actual zoom level you normally use. Log actual results in review/Part_V_Manual_Checks_2026-11-29.csv. The new desktop recording is evidence of the preceding layout problem, not a rendering pass for this update.

Keep the ZIP's source/, review/ and checkpoints/ directories intact for a complete editable handoff. Run node --test source/test_ui.mjs for the DOM-adapter software checks. Browser rendering, physical-phone after-checks, actual keyboard use and final predictive/participant evaluation have separate scopes and cannot be inferred from those software checks.
