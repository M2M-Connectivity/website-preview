# Contributing to the M2M Connectivity AU preview

This file is the working rule for changes to this repository. It was added on 8 December 2026 because the repository had no contributor guide. James Richmond, the repository owner, or the designated release owner approves merges and releases. The release owner's name is not recorded in the repository. Ask rather than guess.

## Branches and pull requests

- Do the work on a branch. Open a pull request into `main`.
- Do not push straight to `main`.
- A push or merge to `main` publishes the GitHub Pages preview. There is no separate deploy step. See [README.md](README.md).
- Leave the pull request open until James Richmond or the designated release owner approves that merge.
- Do not change repository settings or branch protection unless that person has approved that specific change in writing.

Publishing a new `preview.bin` is how the preview site is updated. That publish still goes through a pull request. It still needs the same approval. It still needs a changelog entry.

## Secrets and decrypted content

Do not commit any of the following:

- Passwords, password hints, or sharing instructions that reveal a password.
- Encryption keys, wrapping keys, salts copied out as secrets, or session-storage values captured from an unlocked browser.
- Decrypted HTML, extracted source, or an unpacked maintenance archive.
- API keys, tokens, customer data, or enquiry exports.

`preview.bin` in this public repository is ciphertext. Leave it encrypted. Do not record a password in an issue, a pull request, a commit message, or a chat log attached to the repository.

Changing or rotating a preview password needs documented approval from James Richmond or the designated release owner for that action. A password change is not part of a documentation pull request.

## Indexing

Keep the preview out of search indexes.

- Keep `<meta name="robots" content="noindex,nofollow,noarchive">` on every gate page, including `hero-review/index.html`.
- Keep `<meta name="referrer" content="no-referrer">` on those gates.
- Keep `robots.txt` as `User-agent: *` and `Disallow: /`.

Removing that protection is a launch decision. It is not part of a routine preview publish.

## Language

Write repository text in Australian English. The gates set `lang="en-AU"`. Use Australian spelling in documentation, commit messages, changelog entries, and any copy that is published inside the preview (`catalogue`, `organisation`, `labour` where those words appear).

## Claims

Do not publish an unverified product or technical claim as if it were confirmed.

- Product and Engineering verify technical claims before they are published.
- A claim that appears only in a commit message, a draft, or the encrypted bundle is not verification. The bundle was not reviewed when these docs were written.
- Mark unverified statements as unverified. Do not fill a gap with a plausible stack, route list, token set, or metric.

## AU and NZ stay separate

This repository is the M2M Connectivity AU preview. [nz-website-preview](https://github.com/M2M-Connectivity/nz-website-preview) is the M2M One NZ prototype.

- Do not reuse an AU claim, price, coverage statement, phone number, or legal page on the NZ preview.
- Do not reuse an NZ claim, price, coverage statement, phone number, or legal page on the AU preview.
- Shared engineering (the gate, encryption, Pages) can follow the NZ preview's pattern. Shared copy cannot.

## Accessibility

Preview and production pages are expected to meet WCAG 2.2 Level AA.

- The gate already has a labelled password field and an `aria-live` status line. Keep that when the gate changes.
- Autoplay and crossfading heroes need a reduced-motion path for `prefers-reduced-motion: reduce`, and a way to pause, stop, or hide the motion (WCAG 2.2.2 Pause, Stop, Hide).
- The encrypted site's current compliance is not recorded. A publish that changes the hero should say, in the changelog, what motion the hero uses and how reduced motion is handled. If that has not been checked, say so.

## Mobile performance

At commit `5a2c4a21` each `preview.bin` is 29,179,977 bytes, and the two files are the same blob. That is a large download for a phone.

- When a publish changes `preview.bin`, record the new byte size in the changelog.
- Say what share of the change is embedded media, if that is known. If it is not known, say so.
- A production page is expected to stay usable on a typical mobile connection. No numeric production budget is written down yet. Do not invent one. Ask the release owner if a publish grows the payload further.

## Changelog

Every publish gets an entry in [CHANGELOG.md](CHANGELOG.md).

Include:

- Date and time in AEDT (Australia/Sydney, UTC+11 while daylight saving applies).
- Commit SHA and author, as recorded by git.
- What changed, in plain language.
- Files touched.
- Whether the change reverts an earlier publish. If it does, name that commit. Record the reason when it is known. When it is not known, write that the reason was not recorded.

Documentation-only pull requests get an entry too. Mark them as documentation, so a reader can see that the encrypted preview did not change.

## What a documentation change may touch

A documentation pull request may add or edit markdown such as `README.md`, `CONTRIBUTING.md`, `AGENTS.md`, `CHANGELOG.md`, and files under `docs/`.

It does not, by itself, authorise edits to `preview.bin`, `unlock.js`, `index.html`, `robots.txt`, `.nojekyll`, or anything under `hero-review/`. Those files are the published preview. Changing them is a publish, and it needs the approval above.
