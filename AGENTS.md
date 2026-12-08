# Agent rules for the M2M Connectivity AU preview

Follow [CONTRIBUTING.md](CONTRIBUTING.md). This file restates the rules that an automated publisher has to apply before editing this repository. The git author "Remy" (remy@optiflows.com.au) has published most of the encrypted preview. [docs/NOTE-FOR-REMY.md](docs/NOTE-FOR-REMY.md) is the handover request. It does not authorise a publish.

## Approval

- James Richmond or the designated release owner approves merges and releases. The release owner's name is not recorded in this repository.
- Do not push to `main`. Open a branch and a pull request.
- A push or merge to `main` deploys GitHub Pages. Treat that as a release of the preview.
- Do not merge your own pull request. Leave it for that approval.
- Do not change repository settings, branch protection, or Pages settings unless James Richmond or the release owner has approved that change in writing.
- Do not publish a new preview, and do not change or rotate a password, without documented approval for that specific action.

## Secrets

Never commit a password, key, wrapping key, decrypted page, extracted source archive, API key, or customer record. Never put a password in a commit message, pull request, issue, or log.

Do not bypass the password gate. Do not decrypt `preview.bin` to inspect the site unless the release owner has asked for that review and the decrypted output stays off this public repository.

The wrapped-key map inside `unlock.js` is part of the gate. Do not copy it into documentation, issues, or chat.

## Files that publish the site

`index.html`, `unlock.js`, `preview.bin`, `robots.txt`, `.nojekyll`, and `hero-review/` are the deployed preview. Editing them is a publish, even when the visible copy does not change.

A documentation task does not include those files. Rebuild `preview.bin` only as an approved publish, with a changelog entry, and only through a pull request.

When a future `maintenance/repack` script exists, follow it. Do not invent a repack script that is not backed by the AU source. NZ's scripts are the pattern to match. They are described in [docs/NOTE-FOR-REMY.md](docs/NOTE-FOR-REMY.md). NZ's scripts accept one password from stdin. AU's second password is not covered by those scripts. Do not drop the second password while repacking unless the release owner has approved that.

## Preview safeguards

- Keep `noindex,nofollow,noarchive`, `no-referrer`, and `robots.txt` `Disallow: /`.
- Write docs and published copy in Australian English (`lang="en-AU"`).
- Do not state an unverified product or technical claim as fact. Product and Engineering verify technical claims.
- Do not reuse AU claims on the NZ preview, or NZ claims on the AU preview. Do not copy NZ phone numbers, prices, or legal text into AU files.
- WCAG 2.2 AA is the expectation. Autoplay and crossfading heroes need `prefers-reduced-motion` support and a pause, stop, or hide control. If a publish has not checked that, say so in the changelog.
- Record the `preview.bin` byte size in the changelog whenever it changes. The size at `5a2c4a21` is 29,179,977 bytes.

## Evidence

If the repository does not show a fact, mark it unverified. Do not invent a framework, design token, route list, catalogue source, analytics tag, or form endpoint.

Commit messages describe publishes. They are not a decrypted description of the current site. The two reverts (`933b0729`, `fdccdf16`) restored the previous `preview.bin` blob. Their messages do not record a reason. Do not invent one.

## Changelog

Add a [CHANGELOG.md](CHANGELOG.md) entry for every publish, and for a documentation change that lands on `main`. Use AEDT. Name the commit, the author, the files, and any revert.
