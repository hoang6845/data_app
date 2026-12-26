# Draw Music app data

Public runtime catalog for Draw Music: Doodle to Melody (com.crest.drawing.drawmusic.sketchsound).

- draw_music/v1/manifest.json: schema 1, catalog and stable sample project IDs.
- ar_images: 160 new AR pictures prepared with the existing transparent WebP pipeline.
- bundled_ar_images: original packaged AR art, preserved for reference.
- ar_projects and sample_projects: existing drawing project data (169 sample JSONs unchanged semantically).
- sample_thumbnails: 169 matching new preview PNGs.
- background: 15 existing app backgrounds.

Use a commit-pinned raw GitHub URL for the manifest in Firebase Remote Config. App retains local assets as offline fallback. No app code, private user projects, credentials, ad IDs, fonts or signing files belong here.
