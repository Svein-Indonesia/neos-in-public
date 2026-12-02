# Pengelolaan laporan dan rilis / Maintainer guide

## Reports

Use GitHub Issues for public reports and the existing internal work tracker for actionable engineering work. Choose the affected consumer product. A Stage presentation or sample belongs to Stage; an internal API failure belongs to the affected product.

Use exactly one primary product label and one type label. Add a state label only when useful. Link duplicates to the canonical issue. Close resolved bugs after their fix is available, not just when code is merged. Do not copy private feedback or internal links into public issues.

### Label setup

Run once with an authorized organization GitHub CLI identity (the default GitHub labels bug, enhancement, question and duplicate may already exist). These commands are idempotent:

```sh
repo=Svein-Indonesia/neos-in-public
gh label create 'product:neos' --repo "$repo" --color '2563EB' --description 'NEOS Blender extension' --force
gh label create 'product:stage' --repo "$repo" --color '2563EB' --description 'NEOS Stage and presentation viewer' --force
gh label create 'product:stage-addon' --repo "$repo" --color '2563EB' --description 'Blender to Stage integration' --force
gh label create 'product:web' --repo "$repo" --color '2563EB' --description 'Website and account experience' --force
gh label create 'bug' --repo "$repo" --color 'D73A4A' --description 'Unexpected behavior' --force
gh label create 'enhancement' --repo "$repo" --color 'A2EEEF' --description 'Feature or improvement' --force
gh label create 'question' --repo "$repo" --color 'D876E3' --description 'Question' --force
gh label create 'needs-info' --repo "$repo" --color 'FBCA04' --description 'Additional information needed' --force
gh label create 'confirmed' --repo "$repo" --color '0E8A16' --description 'Confirmed report' --force
gh label create 'in-progress' --repo "$repo" --color '1D76DB' --description 'Work underway' --force
gh label create 'duplicate' --repo "$repo" --color 'CFD3D7' --description 'Duplicate report' --force
```

## Release archives

- Use product-prefixed tags: `neos-vX.Y.Z`, `stage-vX.Y.Z`, `stage-addon-vX.Y.Z`. Use prerelease status for public beta releases.
- Archive exactly the approved public installer bytes; retain the existing runtime release and download infrastructure. Record SHA-256, file size and tested OS/architecture/Blender combinations. Do not infer support from a dependency wheel or build matrix.
- For Stage web releases, use notes and a verified deployment link; no application bundle is required.
- Keep private builds, paid assets, core assets without public redistribution approval and internal data out of this repository.
- Review corresponding-source obligations and third-party licenses before publishing GPL-covered or other licensed binaries. Attach required notices and source materials as applicable.
- Draft, verify, and approve releases before publication. Never replace published installer bytes under the same tag. If an artifact is withdrawn from the runtime distribution, promptly mark the archive withdrawn or remove public access as appropriate.
- Do not create empty or hypothetical releases to reserve future versions.
