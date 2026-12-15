# Astitva Mishra — Portfolio (Windows XP Desktop)

A portfolio built as a working Windows XP desktop: boot sequence, login screen,
draggable icons, XP windows, a real Explorer (breadcrumbs, back/forward, folder
tree, Tiles/Icons/List/Details views, search), project case studies, Start menu,
Run box and Recycle Bin.

## Contents

| File | Purpose |
|---|---|
| `index.html` | The entire site — HTML, CSS, JavaScript, all icons (inline SVG) and the resume PDF (embedded as a data URI). No dependencies, no build step. |
| `Astitva_Mishra_Resume.pdf` | The resume, also available as a plain file. |
| `assets/telemetry/` | Project screenshots used in the satellite telemetry case study. |

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `astitva-mishra-portfolio`).
2. Upload every file in this folder to the **root** of the repository
   (`index.html` must be at the root, not inside a subfolder).
3. Repository → **Settings** → **Pages**.
4. Under *Build and deployment*: Source = **Deploy from a branch**,
   Branch = **main**, Folder = **/ (root)**. Save.
5. The site goes live at `https://<username>.github.io/<repository-name>/`
   after a minute or so.

For a root URL (`https://<username>.github.io/`), name the repository
`<username>.github.io` instead.

## Editing content

Every piece of content lives in one `DATA = { ... }` block near the top of the
`<script>` in `index.html`, marked `EDIT ME`. LinkedIn and GitHub URLs go in
`links`, and certificates go in the `certificates` array — the desktop picks
them up automatically.
