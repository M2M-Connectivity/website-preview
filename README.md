# M2M Connectivity AU: encrypted team preview

This repository is the password-protected GitHub Pages preview of the M2M Connectivity AU website. It is a team preview. Nothing in the repository describes it as the public production site.

The repository is a publishing target. It holds a static password gate and the whole site as one encrypted file. The editable source project is not in this repository. GitHub describes the repository as "Password-protected M2M Connectivity website preview".

These notes were written on 8 December 2026 (AEDT) from the files at commit `5a2c4a21`, the git history, and the GitHub API. Commit messages that describe catalogue, hero, footer, or assistant content are labelled as commit messages. `preview.bin` was not decrypted. Where a fact is still unknown, it is listed under [Known gaps](#known-gaps) or marked unverified.

## Preview

| | |
|---|---|
| Main preview | https://m2m-connectivity.github.io/website-preview/ |
| Hero motion review | https://m2m-connectivity.github.io/website-preview/hero-review/ |

GitHub Pages is enabled. On 8 December 2026 the Pages site was `built`, publishing branch `main` from the repository root. The main URL above is the Pages URL returned for this repository.

## Repository contents

Tree at `5a2c4a21`, before this documentation was added:

| Path | Size | Role |
|---|---|---|
| `.nojekyll` | 0 bytes | Tells GitHub Pages to serve the files as committed, without Jekyll |
| `index.html` | 1,148 bytes | Password gate. `lang="en-AU"`. Title: "M2M Connectivity \| Team preview". Heading: "Website team preview" |
| `unlock.js` | 2,954 bytes | Decrypts `preview.bin` in the browser. The gate loads it as `unlock.js?v=4` |
| `preview.bin` | 29,179,977 bytes | Encrypted, gzipped site. One HTML document after decryption. Contents not inspected |
| `robots.txt` | 26 bytes | `User-agent: *` and `Disallow: /` |
| `hero-review/index.html` | 1,157 bytes | Second gate. Title: "M2M Connectivity \| Hero motion review". Loads `../unlock.js?v=4` |
| `hero-review/preview.bin` | 29,179,977 bytes | Same git blob as the root `preview.bin` (`016f3d33b06e3c963d7069e37772f960a68654bb`) |

There is no `src/`, `package.json`, test, lint, or CI configuration in the repository. The only GitHub Actions workflow that publishes the site is the GitHub-managed "pages build and deployment" workflow.

## How the gate works

Mechanism only. No password, salt value, or wrapping key is recorded here.

1. `index.html` is a small gate with a "Shared password" field and an "Open preview" button. The gate `<main>` starts hidden. A `body:has(main[hidden])` rule keeps the background white until the script decides whether to show the form. The gate has a labelled password field and a status line with `role="status"` and `aria-live="polite"`.
2. `unlock.js` fetches `preview.bin` with `cache: 'no-cache'`. The file layout is a 16-byte salt, a 12-byte IV, then AES-GCM ciphertext. The script derives an AES-GCM 256-bit key from the entered password with PBKDF2-SHA-256 and 600,000 iterations, decrypts, and gunzips the result with `DecompressionStream('gzip')`. That yields one HTML document. `document.open()`, `document.write()`, and `document.close()` replace the gate with that document.
3. After a successful unlock, if the content key is exportable, the script stores it base64-encoded in `sessionStorage` under `au-connectivity-preview-session-v1`. On a later load in the same tab session the script submits the form with that cached key and skips asking for the password. If unlock fails, it clears the slot and shows the form. This session behaviour was introduced in `abd3be6745` ("Restore unlocked Australian preview without displaying the password form").
4. Since `5a2c4a21` ("Accept an additional team password for the encrypted preview", 1 December 2026, 11:28 AEDT, author Codex), a failed direct decrypt can try a second password. `unlock.js` looks up a wrapped-keys map keyed by the payload salt, derives a wrapping key with the same PBKDF2 parameters, unwraps the content key, and decrypts with it. How that second password should be handled when rebuilding the preview is not documented. See [docs/NOTE-FOR-REMY.md](docs/NOTE-FOR-REMY.md).
5. A wrong password shows "Incorrect password. Try again." A load or other failure shows "Could not open the preview. Reload and try again."

`preview.bin` is in a public repository. The preview stays closed because of the password and the PBKDF2 cost. The password is not stored in the repository, and it must not be added.

`/hero-review/` uses the same script. Its relative `fetch('preview.bin')` reads `hero-review/preview.bin`, which is currently the same blob as the root file.

## Publishing

There is no build step in this repository. GitHub Pages serves `main`. A push to `main` is a live deploy of the preview.

At commit `5a2c4a21` the Pages workflow had 29 successful runs, one for each commit then on `main`. Each of those commits was made directly on `main`. A read-only review the same day reported that `main` had no branch protection and that no pull request had been opened. This documentation pass could not re-read classic branch protection (the API returned 403). The repository ruleset list was empty.

[CONTRIBUTING.md](CONTRIBUTING.md) is the working rule from here: change the repository on a branch, open a pull request, and merge only with approval from James Richmond or the designated release owner. A merge to `main` still triggers the Pages deploy. Merging documentation redeploys the same gate and the same `preview.bin`.

## Hero review

`/hero-review/` is a second password-gated entry point. The page title is "M2M Connectivity | Hero motion review". The heading on the gate is "Website team preview", the same heading as the main gate.

At `5a2c4a21` both encrypted files are the same blob, so both URLs open the same encrypted document. The repository does not record a remaining difference for a reviewer to compare. Which hero treatment is approved, and by whom, is not recorded.

What the commits show about this folder (encrypted images were not inspected):

| Commit | When (AEDT) | What the files show |
|---|---|---|
| `60a124c9` | 26 Nov 2026, 00:32 | Folder added. Gate title "Hero image review", heading "Hero image review". The commit message calls it a two-photo hero review |
| `43579488` | 26 Nov 2026, 00:50 | Gate replaced with a redirect to the homepage (`location.replace` of `../`, plus a noscript refresh). The commit message calls this the three-photo autoplay hero, and says the review link points at the same homepage |
| `de42f202` | 26 Nov 2026, 09:06 | Gate restored. Title "Hero motion review". The commit message names a wind turbine and Dugald River hero motion review |
| `575f6077` | 26 Nov 2026, 10:27 | Commit message: "Publish the continuously crossfading hero on both AU preview links". Both `preview.bin` files updated. They are the same blob at `5a2c4a21` |

Other hero-related commit messages, all of which changed only the encrypted file, are in [CHANGELOG.md](CHANGELOG.md). They include autoplay CFA footage (`79046483`) and a compact hero assistant (`52d990e5`). Those descriptions are commit messages, not a decrypted review.

## Indexing protection

Both gates send:

- `<meta name="robots" content="noindex,nofollow,noarchive">`
- `<meta name="referrer" content="no-referrer">`

`robots.txt` is:

```
User-agent: *
Disallow: /
```

Keep both in place for as long as this repository is a preview. A launch plan for titles, descriptions, canonicals, a sitemap, or removing the gate is not in the repository.

## Relationship to the NZ preview

The reference repository is [M2M-Connectivity/nz-website-preview](https://github.com/M2M-Connectivity/nz-website-preview), the password-protected M2M One NZ prototype. Its README and `maintenance/` folder were read for comparison on 8 December 2026 (tree `b186d5ebb6`).

Shared:

- Static GitHub Pages, with `.nojekyll` and no build step in the preview repository.
- A password gate, AES-GCM, and PBKDF2-SHA-256 with 600,000 iterations.
- Session unlock after a successful decrypt.
- `robots.txt` exclusion, and `noindex` on the gate.

Different:

- NZ publishes one folder per route. Each folder has a gate `index.html` and its own `page.bin`. The tree read for this note has 16 of those routes, plus `preview-worker.js` and `transition.js` so a later page can reuse the unlocked session. AU publishes one `preview.bin` for the whole site. `unlock.js` replaces the gate with a single HTML document. Any further routing is inside that document and is unverified.
- NZ keeps an encrypted source snapshot and rebuild scripts in `maintenance/`: `site-source.enc`, `project-source.enc`, `unpack.cjs`, `unpack-project.cjs`, and `repack.cjs`. AU has none of these. See [Known gaps](#known-gaps).
- The NZ README says GitHub Pages forms validate input and show a delivery-not-connected message, and that CMS changes stay in the browser as demo data. Whether the AU preview does the same is unverified. Readable AU files do not submit a form.
- The NZ unpack and repack scripts read one password from stdin. They do not implement the wrapped-key envelope added to AU `unlock.js` in `5a2c4a21`.

AU copy and claims stay on the AU preview. NZ copy and claims stay on the NZ preview. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Known gaps

These are absent from the repository at the time of writing. They are not guesses about the encrypted site.

1. **No source snapshot.** There is no `maintenance/` directory, no `site-source.enc`, and no `project-source.enc`. The editable AU project is not in this repository. Where it lives, and who can access it, is unverified.
2. **No unpack or repack scripts.** There is no documented command to restore the site or to rebuild `preview.bin`. NZ's scripts are the standard to match. They are not copied here, because a script that cannot see the AU source would not be honest.
3. **Stack undocumented.** No framework, bundler, `package.json`, Node version, or test script is in the repository. The NZ README refers to `npm run build` and `npm test` in its restored source project. Whether AU uses that stack is unverified.
4. **Design tokens, components, and templates undocumented.** The gate uses `system-ui` and the colours `#10373b`, `#f5fbfa`, `#49e1d0`, and `#083533`. Those are gate styles. Whether the site inside `preview.bin` uses them is unverified.
5. **Forms, consent, and Sales routing undocumented.** Nothing in the readable files sends an enquiry. Commit `c35fea6f` ("enquiry footer") was reverted by `fdccdf16`. The revert message does not say why. Whether any enquiry path is connected to email or a CRM is unverified.
6. **Analytics undocumented.** No GA4, tag manager, event list, or tracking map is present in the readable files. If the encrypted document contains tags, that has not been inspected.
7. **Route map undocumented.** The decrypted payload is one HTML document. Paths, anchors, and buyer-journey views are known only as commit-message phrases ("three buyer journeys", "unified Australian catalogue", a Semtech story). The pages themselves were not listed from source.
8. **Accessibility of the encrypted site not recorded.** The gate's password field is labelled. Commit messages describe autoplay and crossfading heroes. `prefers-reduced-motion` support and pause controls were not checked.
9. **Approved hero not recorded.** Several hero treatments were published on 26 November 2026. The repository does not say which one is approved.
10. **Preview password custody not recorded.** Who holds the team password, who holds the second password, how they are shared, and how they are rotated is not in the repository. Do not add the passwords.
11. **Production intent not recorded.** Whether this preview is meant to become the public M2M Connectivity AU site, and on which host, is not in the repository.

[docs/NOTE-FOR-REMY.md](docs/NOTE-FOR-REMY.md) asks the publisher of the preview to supply the missing snapshot, scripts, and design notes.

## Public repository

This repository is public. Do not commit an extracted maintenance archive, decrypted HTML, passwords, wrapping keys, API keys, or customer data.

The NZ README gives the same warning for its own preview: do not upload an extracted maintenance archive to the public preview repository, and never put an API key in the repository.

## Further reading

- [CONTRIBUTING.md](CONTRIBUTING.md): branches, review, secrets, language, claims, accessibility, performance, changelog.
- [AGENTS.md](AGENTS.md): the same rules for an automated publisher.
- [CHANGELOG.md](CHANGELOG.md): the 29 commits on `main` before this documentation, including both reverts.
- [docs/NOTE-FOR-REMY.md](docs/NOTE-FOR-REMY.md): what this pull request already documents, and what only the preview publisher can supply.
