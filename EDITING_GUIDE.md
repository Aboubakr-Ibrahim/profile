# Aboubakr Biomedical v1.6 — Editing Guide

This folder is a separate upgrade of Ultimate v1.4. Keep every earlier ZIP as a protected checkpoint.

## v1.6 design safety

The final responsive, viewer, spacing, touch-target, and performance rules live in `v16.css`. Keep the AB logo paths, `.ab-signal-base`, `.ab-signal-sweep`, and the `.hero-name` animation code in `script.js` when editing the hero; these preserve the approved v1.3 identity. Add future design refinements to `v16.css` instead of appending another override block to the historical stylesheets.

## Add an internship photograph

1. Put the optimized image in `assets/images/evidence-plus/`.
2. In `index.html`, find the `evidence-gallery` section.
3. Duplicate one complete `figure` with the class `evidence-item evidence-plus`.
4. Change the image path, alternative text, title, and explanation.
5. Keep the photograph privacy-screened and avoid claims of independent clinical authorization.

Recommended image format: WebP or JPEG, 1600–2200 pixels on the longest side, generally below 500 KB.

## Add a certificate

1. Put the certificate image in `assets/certificates/extended/`.
2. In `index.html`, find `credential-grid`.
3. Duplicate one complete `credential-card` button.
4. Update `data-category`, `data-image`, `data-title`, image path, alternative text, issuer, title, and date.
5. Use one of the existing categories: `quality`, `equipment`, or `healthcare`.

The filters and certificate viewer will include the new card automatically.

## Add a project

Duplicate an existing `project-card` in the `projects` section. Keep the same internal order: status/number, title, focused description, evidence tags, visual, and one clear repository or case-study action.

## Update the CV

Replace `assets/cv/Aboubakr_Ibrahim_Clinical_Field_Service_CV.pdf` with the new PDF while keeping the filename. Both “View CV” and “Download CV” will continue to work.

## Safe editing rules

- Never edit certificate or evidence images to change identity information.
- Keep all essential text visible without relying on animation.
- Use cyan for clinical actions, blue for technology, gold for CV/quality, and green for availability.
- Test at 1440 px, 1024 px, 768 px, 390 px, and 360 px after every significant edit.
- Test navigation, filters, both viewers, viewer close/scroll restoration, CV viewing, CV downloading, email, LinkedIn, and GitHub.

## Main files

- `index.html`: content and page structure.
- `styles.css`: preserved original visual system.
- `release.css`: authoritative v1.5 responsive, motion, viewer and performance layer. Add future corrective rules at the end to avoid legacy conflicts.
- `script.js`: navigation, filtering, viewers, touch controls, and motion behavior.
