# Manual installation

1. Unzip locally. Copy your thirteen final composite PDFs into the exact paths below. The site package intentionally excludes PDFs; do not substitute the earlier working copies.
2. In GitHub on main, choose Add file → Upload files. Drag the extracted contents (not the outer folder or ZIP) into the upload area. Ensure `.nojekyll` is present at the root (create it manually if hidden). The supplied README replaces the initial README while retaining its purpose. Commit the files.
3. Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Open https://kevinhaylett.github.io/Robert_Greene_of_Clare_Hall/ once deployment succeeds. Test all thirteen PDF links.

Browser uploads are limited to 25 MiB per file. If the Monument is larger, host the complete file on your own website or Internet Archive and replace its PDF link in `root_documents/index.html`, `root_documents/README.md`, `root_documents/1727/README.md` and `publication_register.md` with its verified public URL. Do not publish a broken link.

## PDF placement checklist

- [ ] `root_documents/1707/CAP-RG-1707-MI-RT.pdf`
- [ ] `root_documents/1711/CAP-RG-1711-DTD-RT.pdf`
- [ ] `root_documents/1712/CAP-RG-1712-PNP-RT.pdf`
- [ ] `root_documents/1712/CAP-RG-1712-GS-RT.pdf`
- [ ] `root_documents/1721/CAP-RG-1721-LWT-RT.pdf`
- [ ] `root_documents/1727/CAP-RG-1727-ECF-RT.pdf`
- [ ] `root_documents/1729/CAP-RG-1729-AE-RT.pdf`
- [ ] `root_documents/1730/CAP-RG-1730-AE-RT.pdf`
- [ ] `biography/CAP-RG-2026-ML-PE.pdf`
- [ ] `biography/CAP-RG-2026-NPM-PE.pdf`
- [ ] `biography/CAP-RG-2026-CR-PE.pdf`
- [ ] `readings/CAP-RG-2026-RF-PE.pdf`
- [ ] `readings/CAP-RG-2026-ST-PE.pdf`

## Updating

Add a PDF to its category, update that category’s HTML and README and add a register entry. Update home counts only if desired. Keep existing PDFs when issuing revisions. No build tools, JavaScript or automated pushes are required.
