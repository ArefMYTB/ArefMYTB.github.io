# Aref Tabatabaei — Computer Vision Portfolio

A static portfolio built for GitHub Pages. No npm, build tool, backend or API key required. Dark mode is the default; the light/dark switch persists the visitor's preference locally.

## Publish

Extract the ZIP and copy its contents (including `.nojekyll`) to the root of `ArefMYTB.github.io`. Preserve `.git/` and any unrelated repository files. Back up or branch the old site first. GitHub Pages should serve the root of the `main` branch (Settings → Pages). Commit and push. The site uses relative local links and the existing public URL.

Preview locally: `python -m http.server 8000`, then open `http://localhost:8000`.

## Edit content

- `index.html`: homepage, project cards, research, professional experience, skills, awards and contact.
- `assets/images/profile.jpeg`: replace with your preferred JPEG profile photo (square or portrait crop recommended).
- `assets/Aref-Tabatabaei-Resume.pdf`: replace with the latest public resume, keeping the filename.
- `projects/*.html`: individual project case studies.
- `assets/images/`: original paper figures and supplied README screenshots, including cropped derivatives.
- `assets/papers/`: original author-supplied papers.
- `assets/figures/`: conceptual diagrams, not model predictions.
- `assets/style.css`: theme tokens, technical grid, typography and responsive layout.
- `assets/site.js`: theme toggle, filters and before/after slider.

## Evidence and scope

The ICLR Tiny Papers 2024 and arXiv artifact-removal pages use original author-supplied figures and paper-reported scores. The medical MRI and image captioning pages use the supplied screenshots. Sign recognition reports 86% accuracy on the four-class subset and 596K trainable parameters per model, as described in the supplied README; the split is unspecified. Medical training loss is not a Dice score. No unreported quantitative outcomes or deployment claims have been added. YOLOv8 and reference-guided inpainting use conceptual diagrams because no outputs were supplied. Ongoing Concordia research is described at resume level, with no unpublished results or planned conference submission. Commercial work is summarized at resume level only; review these public descriptions and figure reuse rights before publishing.

The sign-language video is linked and embedded via the supplied GitHub attachment URL. Its playback could not be verified in the build environment. To self-host, copy your MP4 to `assets/images/sign-language-demo.mp4` and replace the video source and direct link in `projects/sign-language.html`.

The included light-mode resume is unchanged from the uploaded final PDF; its previously discussed raw PDF extraction-order limitation is not fixed by this website. External GitHub, LinkedIn and paper links are carried forward from the resume and previous portfolio; external availability was not verified. No live deployment was performed.

## Build checks

Local asset paths, internal navigation anchors, image integrity, heading/alt-text checks and JavaScript syntax passed. Browser navigation is blocked in this environment, so interactive behavior, final responsive rendering and external video playback must be confirmed locally before publishing.
