# Oliver Portfolio

Static personal portfolio, published with GitHub Pages and also deployed to EdgeOne.

Public website: https://heyi-oliver.github.io/oliver-portfolio/

## GitHub Pages

Publish from the `main` branch, repository root (`/`). The `.nojekyll` file serves the static assets directly. All asset URLs are relative so the project subpath works without rebuilding.

## Deployment

- Framework: Other / static HTML
- Root directory: repository root
- Build command: leave empty
- Output directory: `.`
- Production branch: `main`

The HTML references local assets. Keep all files together. Videos use adaptive HLS with 720p and 480p renditions; audio and images load separately. No backend, environment variables, or package install is required.

All portfolio materials belong to their respective rights holders. The bundled hls.js player retains its upstream license.
