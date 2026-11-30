# NBA Contract Lab P4.33 Mobile Contract Breakdown Fix

Prepared November 29, 2026. Pricing remains P4.25.

Open index.html in a browser. The attached P4.31 file matched the prior handoff exactly. This update gives the Contract Breakdown table a horizontal scrolling area on narrow screens, keeps labels and full currency values on single lines, adds a short mobile scrolling hint and names the scroll region for keyboard/screen-reader access. The readable table width applies regardless of the viewport breakpoint. The footer uses 1 yr / 2–5 yrs; shortening this label does not change any calculation. Exported contract filenames now match P4.33.

To update the visible website, replace the GitHub Pages publishing directory's index.html with this complete index.html. It contains all app code/data/styles, so separate app/CSS files are not needed to run it. No deployment was performed here. Keep the original P4.31 artifact as checkpoint history.

For the editable source and test handoff, retain this ZIP's folder structure: source/, review/ and checkpoints/ are directories. Do not flatten their contents into the root. Existing unrelated repository files, including CNAME, should stay intact. The archived P3.08 HTML is checkpoints/part-iii-p308/index.html.

Run node --test source/test_ui.mjs from this publication directory for the software checks. Rebuild UI edits with python3 source/rebuild_ui.py (lxml required for rebuilding only).

After publishing, check the breakdown on your actual phone: swipe the table to reveal every column, confirm headers/totals/AAV stay intact, and test one-, three- and five-year terms plus final-year options. Check the source links and exported JSON. Enter actual results in review/Manual_Checks_2026-11-29.csv; unrun rows remain pending. The supplied original phone screenshot is a documented finding, not a corrected-device pass. Browser execution was unavailable here because the binaries were missing and the installation download was blocked.
