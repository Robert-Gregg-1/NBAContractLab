# GitHub Pages upload checklist — F6.01

1. Open https://github.com/Robert-Gregg-1/NBAContractLab on the `main` branch.
2. Extract `NBA_Contract_Lab_F601_GitHub_Upload.zip` locally.
3. Use **Add file → Upload files** and upload the extracted folder's contents into the repository root. Do not upload the outer folder as a nested directory.
4. Confirm that `index.html` replaces the old root index and that `source/`, `review/`, and `checkpoints/part-iii-p308/` appear at the repository root.
5. Commit with a message such as `Publish F6.01 website`.
6. Open the repository's Actions tab. Wait for the GitHub Pages build/deploy workflow for that commit to finish successfully.
7. Open https://robert-gregg-1.github.io/NBAContractLab/ in a signed-out/private browser window. Verify the six summary cards, both tabs, salary-reference behavior, and the model-coverage/missing-input holds.

The existing repository's files outside the paths listed in this package should be kept. If the browser upload is awkward for the large `index.html`, use GitHub Desktop or a local Git checkout and copy these extracted files into the repository root before committing.
