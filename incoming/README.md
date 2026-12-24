# Incoming image packages

Binary zip packages cannot be uploaded through the text-only GitHub connector,
and workflow files cannot be edited without the workflows permission.
The 200 main-dish preview images therefore travel as base85 text in
`recipes/images-b85/` on the design branch and are decoded in the browser by
the preview-only loader in `assets/takka-plus.js`.
When real image files are uploaded, remove that loader and the b85 folder.

Deploy trigger 2026-12-24: cards-fix cache bu (design bb322e87).
