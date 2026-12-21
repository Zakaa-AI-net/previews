# AGENTS.md

Public preview pages Zakaa builds for prospective clients. One folder per preview, one page per folder, published straight from `main` by GitHub Pages at `https://zakaa-ai-net.github.io/previews/<folder>/`.

The folders are generated output. Do not treat this repository as a codebase: there is no build, no test, no application, and no shared stylesheet.

## How a preview is produced

1. Copy `template-preview.html` to a new folder named `p-xxxx` (four letters or digits, matching the existing folders), as `index.html`.
2. Replace every placeholder: `{{COMPANY_NAME}}`, `{{AREA}}`, `{{ACTIVITY}}`, `{{PHONE_E164}}`, `{{PHONE_E164_DIGITS}}`, `{{PHONE_DISPLAY}}`, `{{DRAWING_NO}}`, `{{PUBLISH_DATE}}`.
3. Replace the three `<li>` services with ones that match the company's activity.
4. Keep the top preview banner, the `noindex, nofollow` tag, the services note, and the absence of photos, counts, ratings, certificates, prices and forms. Those omissions are the design, not an oversight.

## What `template-preview.html` is

The approved design (21 Dec 2026) and the only source of the layout: self-contained HTML with inline CSS, the paper grid, the Arabic type stack, the two contact buttons and the preview banner. A folder is a filled copy of it. To change the design, change the template and republish the folders that need it. Never restyle a single folder.

## Taking a preview down

Delete the folder from `main`. Pages republishes on the push and the URL stops resolving. Nothing else references a preview folder, so there is nothing else to clean up.

## Rules

- One `index.html` per folder, self-contained. No shared assets, no second file, no external JS or fonts.
- Do not hand-edit a published folder beyond filling the placeholders.
- Every page stays `noindex, nofollow`. A preview must never be presented as the company's official site; the banner and the description line say so.
- The repository is public. A page carries only what the client approved for the preview: no internal notes, no pricing, no contract terms, no customer lists, no analytics.
- The repository README is one line. This file is the contract.

## Current state

- Active. Newest preview 2026-12-21; 22 preview folders on `main`.
- The served page is the source of truth. If a folder and the template disagree, the template is right and the folder is stale.
