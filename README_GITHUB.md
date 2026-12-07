# NBA Contract Lab — F6.01 GitHub Pages publication

This publication is the supplied F6.01 standalone website. It retains the P4.25 pricing model and uses the 437-profile roster snapshot.

## Publication record

**Status: published.** The F6.01 site is live at https://robert-gregg-1.github.io/NBAContractLab/

- Deployment date: December 5, 2026
- Deployment commit: [`47301fb5edf8`](https://github.com/Robert-Gregg-1/NBAContractLab/commit/47301fb5edf860aa36f1dfa4785dce1b76693dd8)
- GitHub Pages workflow: [successful build and deploy](https://github.com/Robert-Gregg-1/NBAContractLab/actions/runs/47548477497)

The recorded workflow completed its build, deploy, and status-report jobs successfully.

## Future publication procedure

Upload the **contents of this folder** to the repository's existing GitHub Pages publishing root (the repository root on `main`). Replace the existing `index.html`; add or update the accompanying `README.md`, `README_GITHUB.md`, `publication-manifest.json`, `F601_Build_Verification.json`, `checkpoints/`, `review/`, and `source/` paths. Keep unrelated repository files and the existing Git history. Do not upload this ZIP as the site's `index.html` and do not nest the files inside another `NBA_Contract_Lab_F601_GitHub_Upload/` directory.

For each future publication, confirm that its GitHub Pages workflow succeeds before treating the site as updated.

## Version and scope

- Interface revision: F6.01
- Pricing model: retained P4.25
- Roster profiles: 437
- Supported model estimates: 343
- Withheld profiles: 92 missing-input holds and 2 model-coverage holds
- Current-season salary references: 437 (reference display only; not model inputs)
- Automated interface tests: 14 passed, 0 failed
- Local browser workflow record: 9 scenarios, 29 assertions passed

Public deployment is confirmed by the workflow linked above. Visible viewport layout acceptance and physical-phone testing are not asserted by this build record. The 79-case accuracy audit remains retrospective development evidence, not a blind final predictive test.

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


The successful Pages workflow confirms the deployment action completed. A separate signed-out visual inspection of the rendered page is not recorded here; visible viewport and physical-phone acceptance are not claimed.
