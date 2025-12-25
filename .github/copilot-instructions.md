<!-- Short, focused guidance for AI coding agents working in this repo -->
# Copilot instructions — tickets for xmas_files

Overview
- This repository holds ticket assets and a simple HTML ticket preview. Primary files:
  - `tickets with logos.html` — single-file HTML preview using absolute Windows image paths.
  - `colorschememapping.xml` — color mapping used for branding/colors.
  - `filelist.xml` — manifest/list of asset filenames (update when adding images).
  - `themedata.thmx` — Office theme package (zip-like archive).

Big picture / intent
- This is an assets + preview repo (no build system). Changes typically add or swap logos and update the HTML preview and `filelist.xml`.
- Keep changes minimal and reversible: edits are visual/content updates, not executable code.

Conventions & patterns (do not invent new ones)
- Filenames currently contain spaces and Windows absolute paths (e.g., C:/Users/joan_/Documents/...). Prefer converting to relative paths when adding files.
- When adding a new logo: 1) add the image file to the repo root, 2) add its entry to `filelist.xml`, 3) update `tickets with logos.html` to reference the relative path.
- `themedata.thmx` is an Office theme (treat as a zip container when inspecting). Avoid changing internal GUIDs or structure unless you know Office theme packaging.

Examples from repo
- Image references in `tickets with logos.html`:

  <img src="C:/Users/joan_/Documents/tickets for xmas_files/canucks_logo.png" alt="Vancouver Canucks Logo">

- When converting to relative paths, use `canucks_logo.png` (placed in repo root) and update the HTML accordingly.

Developer workflows (no build system)
- Quick visual check: open `tickets with logos.html` in a browser or use VS Code Live Server.
  - PowerShell open command:

```powershell
Start-Process "tickets with logos.html"
```

- Inspecting `themedata.thmx` (Windows PowerShell):

```powershell
Copy-Item themedata.thmx themedata.zip
Expand-Archive themedata.zip -DestinationPath themedata_extracted
# After changes: Compress-Archive -Path themedata_extracted\* -DestinationPath themedata_new.zip; Rename-Item themedata_new.zip themedata.thmx
```

Agent guidelines (what to do / what to avoid)
- Do: make small, focused edits (update one image + manifest entry + HTML), provide a short PR description mentioning files changed.
- Do: prefer relative paths; add new image files to the repo root and update `filelist.xml`.
- Do not: change `themedata.thmx` internals unless necessary; do not canonicalize all filenames without user approval (spaces are used in filenames here).
- When referencing repository files in suggestions, include exact file path and example diff/patch snippets.

If something is unclear
- Ask for clarification when a requested change touches `themedata.thmx` internals or bulk-renames files.

End of instructions — ask the user for feedback on missing or unclear items.
