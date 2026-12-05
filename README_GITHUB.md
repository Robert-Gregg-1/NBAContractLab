# NBA Contract Lab — F6.01 GitHub Pages publication

This publication is the supplied F6.01 standalone website. It retains the P4.25 pricing model and uses the 437-profile roster snapshot.

## Publish

Upload the **contents of this folder** to the repository's existing GitHub Pages publishing root (the repository root on `main`). Replace the existing `index.html`; add or update the accompanying `README.md`, `README_GITHUB.md`, `publication-manifest.json`, `F601_Build_Verification.json`, `checkpoints/`, `review/`, and `source/` paths. Keep unrelated repository files and the existing Git history. Do not upload this ZIP as the site's `index.html` and do not nest the files inside another `NBA_Contract_Lab_F601_GitHub_Upload/` directory.

The existing public URL remains `https://robert-gregg-1.github.io/NBAContractLab/`. A successful GitHub Pages workflow run is required before treating the site as updated.

## Version and scope

- Interface revision: F6.01
- Pricing model: retained P4.25
- Roster profiles: 437
- Supported model estimates: 343
- Withheld profiles: 92 missing-input holds and 2 model-coverage holds
- Current-season salary references: 437 (reference display only; not model inputs)
- Automated interface tests: 14 passed, 0 failed
- Local browser workflow record: 9 scenarios, 29 assertions passed

The public deployment and visible viewport/physical-phone acceptance are not asserted by the local build package. The 79-case accuracy audit remains retrospective development evidence, not a blind final predictive test.

## Local checks

From this folder:

```sh
node --test source/test_ui.mjs
```

To rebuild the standalone UI after a source change:

```sh
python3 source/rebuild_ui.py
```

Python 3 and `lxml` are required only for rebuilding. Opening `index.html` requires no server or package installation.

## Preserved checkpoint

`checkpoints/part-iii-p308/index.html` preserves the standalone P3.08 checkpoint. The archive's SHA-256 is recorded in `publication-manifest.json`.
