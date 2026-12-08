# Note for Remy

**To:** Remy (git author `Remy <remy@optiflows.com.au>`), who authored 18 of the 29 commits on `main` and has been publishing this preview.
**From:** Documentation added for James Richmond to review. James is the repository owner.
**Date:** 8 December 2026 (AEDT)
**Status:** Request. This pull request does not authorise a publish, a password change, a merge, or a change to repository settings.

## Approval

Do not publish anything from this repository, and do not change or rotate a preview password, unless James Richmond or the designated release owner has approved that specific action in writing.

The designated release owner's name is not recorded in this repository. Until it is, James's approval is the one this note relies on.

Please leave this pull request open for James to review. Please do not merge it as part of answering the request.

Do not send passwords, keys, wrapping keys, or decrypted HTML in a reply on the pull request. The repository is public.

## What this pull request documents

Documentation only. These files are new:

| File | What it covers |
|---|---|
| `README.md` | Purpose, preview URLs, repository contents, the gate at mechanism level, publishing (push to `main` deploys Pages), `/hero-review/`, indexing protection, how this repo relates to `nz-website-preview`, and known gaps |
| `CONTRIBUTING.md` | Branches and pull requests, approval, secrets, `noindex` and `robots.txt`, Australian English, claims, AU/NZ separation, WCAG 2.2 AA, mobile payload size, changelog |
| `AGENTS.md` | The same rules written for an automated publisher |
| `CHANGELOG.md` | All 29 commits before this documentation, in AEDT, including both reverts |
| `docs/NOTE-FOR-REMY.md` | This note |

Unchanged, on purpose: `preview.bin`, `unlock.js`, `index.html`, `robots.txt`, `.nojekyll`, and everything under `hero-review/`.

Merging to `main` will still start a GitHub Pages deploy. The deploy would serve the same gate and the same ciphertext. That is still a deploy, so it waits for James or the release owner.

Facts below were checked on 8 December 2026 against commit `5a2c4a21` and against the NZ preview tree `b186d5ebb6`. Anything not in those sources is marked unverified.

## What only you can supply

The AU repository has the gate and the ciphertext. It does not have the editable project. Please add the missing pieces in a later pull request for review. Please do not put them straight on `main`.

### 1. Encrypted source snapshot and scripts

Please match the NZ preview's `maintenance/` folder. NZ's names, and what each one is there:

| NZ file | What it is | What we need for AU |
|---|---|---|
| `maintenance/site-source.enc` | Encrypted archive of the built static site (`dist/`) | The same for the AU build |
| `maintenance/project-source.enc` | Encrypted archive of the source project (`git archive HEAD` in the NZ script) | The same for the AU source project |
| `maintenance/unpack.cjs` | Decrypts `site-source.enc` to stdout as a tar.gz. Password from stdin only | The same |
| `maintenance/unpack-project.cjs` | Decrypts `project-source.enc` the same way | The same |
| `maintenance/repack.cjs` | Rebuilds the encrypted preview from a restored source project | An AU equivalent that rebuilds this repository's layout |

NZ's README already documents the restore and rebuild commands: the password is read silently in the shell, passed on stdin, then unset. The three scripts were read for this note. They take one password from stdin and they do not write it into a file. `repack.cjs` checks that password against the current `page.bin` before it writes, refreshes both `.enc` archives, checks that each rebuilt page decrypts back to the HTML it just wrote, and checks that the project archive decrypts to the same bytes. They do not implement a wrapped-key envelope.

AU is different, and the difference matters for the script:

- The published site is one `preview.bin` (plus `hero-review/preview.bin`), not a `page.bin` per route. `unlock.js` gunzips a single HTML document and replaces the page with `document.write`.
- Since `5a2c4a21` (1 December 2026, 11:28 AEDT, git author Codex), `unlock.js` can accept a second password. If the direct decrypt fails, it unwraps the content key from a stored envelope. The map is keyed by the payload salt. The map is not copied into this note.

Please document how repacking should treat that second password:

- Should both passwords keep working after a rebuild?
- Who is the second password for, and who asked for it on 1 December?
- Does `repack` need to write a new envelope, or does a rebuild replace the ciphertext and drop the second password?

If you use different file names, include a short mapping to the five NZ names above.

Do not upload an extracted archive, a decrypted page, or a password. The NZ README warns against uploading an extracted maintenance archive to the public preview repository. The same rule applies here.

### 2. Stack, design, and content

The readable AU files do not say what the site is built with. Please document the following, in `README.md` or under `docs/`, and mark anything you cannot confirm.

1. **Stack and build.** Framework, build tool, Node version, source layout, and the npm scripts (including whether `npm run build` and `npm test` exist). How that source relates to the two `.enc` archives.
2. **Design tokens.** Colour, type, spacing, grid, breakpoints, radii, shadows, motion. The gate uses `#10373b`, `#f5fbfa`, `#49e1d0`, `#083533`, and `system-ui`. Say whether those are site tokens or gate-only.
3. **Components and templates.** Header, navigation, hero, cards, filters, footer, assistant panel, forms, and the layouts that use them.
4. **Catalogue.** Where catalogue data lives, its fields and categories, how filters and sort work, and what "source-checked filters" means in `471a25dc`. Commit message only so far.
5. **Brand.** Semtech and M2M Connectivity logo use, and what the Patch monogram is (`2dfbf338`). Whether Patch is approved branding is unverified.
6. **Hero.** Every treatment the commits name: two-photo review (`60a124c9`), three-photo autoplay (`43579488`), autoplay CFA footage (`79046483`), wind turbine and Dugald River motion (`de42f202`), continuously crossfading hero (`575f6077`). Which one is live, which one is approved, and who approved it. What `/hero-review/` is for now that both `preview.bin` files are the same blob.
7. **Ask Patch.** What it is (`6ca06671` and the commits after it), where answers and cited PDFs come from, whether answers are curated or generated, what the guardrails are, and whether it is approved for launch. Unverified from this repository.
8. **Navigation.** The "three buyer journeys" (`df15c5cc`) are not named in the repository. Please name them, and list the views a sitemap would need. The decrypted payload is one HTML document, so internal routes are unverified. A per-route `page.bin` layout like NZ is a possible later change. It is not requested as part of answering this note. If the site stays one document, please list the in-page routes instead.
9. **Forms, consent, and Sales.** Which forms exist, where they submit, the consent wording, and how an enquiry reaches Sales. The NZ preview tells visitors that online enquiries are not connected on GitHub Pages. Whether AU does the same is unverified. Please also say why the enquiry footer in `c35fea6f` was reverted by `fdccdf16` about ten minutes later. The revert message does not say.
10. **Analytics.** Whether GA4, a tag manager, or any other tag is present, the events, UTM handling, and the tracking map. If none of that is implemented, please say so.
11. **Accessibility.** Status against WCAG 2.2 AA. In particular, autoplay and the crossfade: `prefers-reduced-motion`, and a pause, stop, or hide control. No audit is recorded in this repository.
12. **Performance.** Why the payload is 29,179,977 bytes, how much of that is embedded media, what a mobile visitor actually downloads, and what has to change before production. The right production size is not recorded here. Please do not invent a target. Propose one for the release owner to accept.
13. **Launch SEO.** The preview is `noindex`, with `robots.txt` disallowing `/`. What is planned for titles, descriptions, canonicals, a sitemap, and structured data when the gate comes off. Unverified.
14. **Claims.** Which technical claims on the AU site Product or Engineering have verified, which claims are AU-only, and a confirmation that NZ claims have not been reused here unverified.

### 3. Open questions

1. Where does the editable AU source live today, and who has access?
2. Is the AU site one document with in-page navigation, or should it be split into per-route folders the way NZ is?
3. What is `/hero-review/` for now, given `hero-review/preview.bin` matches the root `preview.bin`?
4. Which hero variant is approved, and by whom?
5. Why were "buyer search suggestions and grouped results" (`9f78197b`, reverted by `933b0729`) and the "homepage story and enquiry footer" (`c35fea6f`, reverted by `fdccdf16`) reverted? Both reverts restored the previous `preview.bin` byte for byte. The messages do not say why.
6. Are enquiry forms connected to email or a CRM in this preview, or are they not connected, as on the NZ preview?
7. Is any analytics tag or tag manager present?
8. Who is the release owner for this preview? Who holds the team password, who holds the second password, and how are they rotated? (The answer belongs in an approved channel. It does not belong in this repository.)
9. What is the role and authority of the git author "Remy" (remy@optiflows.com.au) on this repository? A read-only architecture note prepared the same day quotes the team onboarding pack as saying not to use an OptiFlows account as a substitute for an approved account. That pack was not re-opened for this pull request. Please confirm the role, and which account should author future commits. This question is unverified beyond the git author line and that note.
10. Is this preview intended to become the production M2M Connectivity AU site? If so, on what hosting? No date is recorded, and this note does not set one.

## What not to change while answering

- Do not decrypt the preview into this repository.
- Do not edit `preview.bin`, `unlock.js`, `index.html`, `robots.txt`, `.nojekyll`, or `hero-review/` in the pull request that only adds the snapshot and the docs, unless James or the release owner has approved a publish of new ciphertext.
- Do not drop `noindex` or the `robots.txt` disallow.
- Do not reuse NZ contact details, prices, or legal copy on the AU preview.
- Do not merge to `main` without the approval at the top of this note.
