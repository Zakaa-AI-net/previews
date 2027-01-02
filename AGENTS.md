# AGENTS.md

## What this is

Public preview pages Zakaa builds for prospective clients. One folder per preview, one page per folder, published straight from `main` by GitHub Pages at `https://zakaa-ai-net.github.io/previews/<folder>/`.

The folders are generated output. Do not treat this repository as a codebase: there is no build, no test, no application, and no shared stylesheet.

## Stack

- Static HTML only, one file per preview, with inline CSS and no JavaScript.
- No build, no dependencies, no package manager. GitHub Pages serves the repository as it is.

## Entry points

- `template-preview.html` the approved design (21 Dec 2026) and the only source of the layout.
- `p-xxxx/index.html` one published preview. The folder name is four letters or digits.
- `README.md` one line. This file is the contract.

## Run

- Nothing to build or install. To look at a preview, open its `index.html` in a browser, or serve the repository root with any static file server and open `/p-xxxx/`.

## Test

- No test suite. Before publishing, check the page at phone and desktop widths and confirm three things: the preview banner is at the top, the `noindex, nofollow` meta is present, and the page is still a single self-contained file.

## Deploy

- GitHub Pages serves `main`. A push publishes, usually within a minute.
- To take a preview down, delete its folder and push. The URL stops resolving; nothing else references the folder, so there is nothing else to clean up.

## Conventions

- Produce a preview by copying `template-preview.html` to a new `p-xxxx/index.html`, then replacing every placeholder: `{{COMPANY_NAME}}`, `{{AREA}}`, `{{ACTIVITY}}`, `{{PHONE_E164}}`, `{{PHONE_E164_DIGITS}}`, `{{PHONE_DISPLAY}}`, `{{DRAWING_NO}}`, `{{PUBLISH_DATE}}`.
- Replace the three `<li>` services with ones that match the company's activity.
- Keep the preview banner, the `noindex` tag, the services note, and the absence of photos, counts, ratings, certificates, prices and forms. Those omissions are the design, not an oversight.
- Never hand-edit a published folder beyond filling the placeholders, and never add a shared asset or a second file: each preview stays one self-contained `index.html`.
- Change the design in the template, then republish the folders that need it. Never restyle a single folder.
- This repository is public. A page carries only what the client approved for the preview: no internal notes, no pricing, no contract terms, no customer lists, no analytics.
- A preview is never presented as the company's official site. The banner and the description line say so.

## Current state

- Active. Newest preview 2027-01-02; 14 preview folders on `main`.
- If a folder and the template disagree, the template is right and the folder is stale.

## Pointers

- `template-preview.html` the design and the placeholder list.
- `p-xxxx/` the published previews.
- `README.md` one line.

## Scoped exception, 29 Dec 2026

For the `p-a7v2`, `p-b9k4`, and `p-c6m8` previews for الأهرام للمقاولات only, free-licensed construction photos and one Pexels background video are allowed because the owner asked for them directly in Telegram voice note 300102366. Keep the files local under each preview folder, and record Pexels source pages, file URLs, and license in `CREDITS.md`, not on the pages. Treat all stock imagery as illustrative, not as company project evidence. This one-off exception does not change the photo-free default. Future previews remain photo-free unless the user says otherwise.

## Scoped exception 2, 29 Dec 2026

For the `p-n4t8`, `p-h6w3`, and `p-d2q9` previews for شركة المهندس إبراهيم سليمان للمقاولات only, the same exception applies: one Pexels background video and free-licensed construction photos are allowed because the owner asked for them directly in Telegram message 302732003 ("استخدم فيديو في خلفية الهيرو او صور ليها علاقة بالشركة او النشاط"). Media stays local in each preview folder, sources and creators are recorded in `CREDITS.md`, and every page labels its media as illustrative, not the company's projects. These three previews run for 5 days (owner corrected the window on 2 Jan 2027). The clock starts on the first send and no calendar date is written until that send date is known: takedown = send date + 5 days. This does not change the photo-free default for future previews.

## Scoped exception 3, 2 Jan 2027

For the `p-s8d4`, `p-t6w9`, and `p-b5k9` previews for شركة أبناء سعد للمقاولات العامة only, the owner asked for background video or imagery related to the company's activity (WhatsApp voice note, 2 Jan 2027, 00:00). Two of the three carry a Pexels background video and one carries a photo grid; media stays local in each preview folder, sources and creators are in `CREDITS.md`, and every page labels its media as illustrative, not the company's projects. These three run for 5 days. The clock starts on the first send and no calendar date is written until that send date is known: takedown = send date + 5 days. No address or area is shown on these pages: public search found a Google Maps listing under the same name in El Hawamdeya, Giza, but nothing ties it to the prospect's phone number, so the area line is left out rather than guessed. This does not change the photo-free default for future previews.
