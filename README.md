# Blender Anime Workflow — Work Note

A single-file, self-contained reference note on a cel-shaded (NPR) anime pipeline
in Blender EEVEE: scene profile, measured render times, shader-node decisions, and
where an AI texture pipeline does and does not fit.

Not a showcase. It is a lookup document.

## What's in here

| File | Purpose |
|---|---|
| `index.html` | The whole site. HTML + Tailwind (Play CDN) + a little JS. |
| `README.md` | This file. |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll. Leave it alone. |

There is no build step. Open `index.html` in a browser and it works.

## Deploying to GitHub Pages

The repo is set up so Pages serves from the repository root on `main`.

To point it at a custom domain:

1. In the repo, go to **Settings → Pages → Custom domain**.
2. Enter the domain, e.g. `notes.yourdomain.com`.
3. At your DNS provider add a `CNAME` record:
   - `notes` → `matyasmarton.github.io`
4. Tick **Enforce HTTPS** once the certificate is issued.

For an apex domain (`yourdomain.com`) use `A` records to GitHub's four IPs
instead, or a `CNAME` on `www`.

GitHub will write a `CNAME` file into the repo when you set the custom domain —
commit it.

## Editing the note

Everything about how to edit lives in the HTML comment block at the top of
`index.html`. It covers section structure, table markup, the colour palette,
and which utility classes are house style.

Short version:

- **Content** lives in `<section id="sN">` blocks inside `<main>`.
- **Nav** is the `#toc` block — one `<a class="chip">` per section.
- **Tables** are `<div class="tblwrap"><table class="tbl">…</table></div>`.
  Do not put utility classes on cells; `.tbl` styles them all.
- **Colours** are defined once in `:root` and mirrored in `tailwind.config`.
  There are five: `ink`, `paper`, `shade`, `accent`, `mute`.
- **Headings** use `.display` (Impact stack). Never body text.
- **Visual language** is hard 3px borders, flat fills, 6px offset shadows.
  No gradients, no blur, no rounded corners, no serifs. Keep it consistent.

## Design constraints (deliberate)

- One accent colour: anime red `#E8342A`
- Black / off-white / red only
- Impact (or fallback) for display type, system sans for body
- Cel-shaded / manga visual language: hard edges, halftone strip, offset shadows
- Reads as a printed reference sheet, not a landing page

## A note on the numbers

Every measurement was taken on:

- Apple M3 Pro, 18-core GPU, 36 GB unified memory
- macOS 26.6
- Blender 4.0.2 and Blender 5.3.1

Render times are scene-specific and frame-specific. The same scene varied from
0.52 s to 0.92 s per frame depending on what the camera was pointed at.
**Re-measure before trusting these figures on different hardware or a different
scene.**

Section 08 is a corrections log. Keep it. It exists so figures that turned out
to be wrong do not get re-quoted from memory.

## Licence

Private working notes. No licence granted.
