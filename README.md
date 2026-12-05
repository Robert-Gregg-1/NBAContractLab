# NBA Contract Lab — F6.01

This is the final supplied standalone website. It presents hypothetical 2027–28 first-year market value and retains the P4.25 pricing model. It is self-contained: open `index.html` in a modern browser; no local server or package installation is required.

## Current scope

- 437 roster profiles and 437 displayed current-season salary references
- 343 supported experimental salary estimates
- 92 missing-input holds and 2 model-coverage holds, intentionally withheld
- Current-salary references are display context, not model inputs
- 14 automated interface checks pass
- The saved browser workflow record contains nine scenarios and 29 passing assertions

The 79-case price audit remains retrospective development evidence. Blind final predictive accuracy, calibrated ranges, complete CBA legality, visible phone acceptance and a scored participant study are not claimed.

## Test and rebuild

Run from this folder:

```sh
node --test source/test_ui.mjs
```

Rebuild the standalone HTML after an interface-source change:

```sh
python3 source/rebuild_ui.py
```

Rebuilding requires Python 3 and `lxml`. The source helper retains the supplied model/data prefix while rebuilding the UI layer. The full model/data snapshot remains embedded in `index.html`.

## GitHub Pages

To publish this build, replace the repository-root `index.html` with this file and commit the accompanying source/review/manifest files. Keep unrelated repository files and the P3.08 historical checkpoint. Then confirm the GitHub Pages Actions workflow succeeds and inspect the deployed page while signed out. A local package or successful Node test run alone does not prove that a public deployment has completed.
