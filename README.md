# Voxygen-map-storage

This repository is the **source-image storage** for the Voxygen world map publication pipeline.

It is intentionally separate from both the application backend and the static map-assets deployment:

- `CounterBoard/Voxygen` receives an authenticated upload from the main inspector and streams the original image to this repository's GitHub Release. It then dispatches the map-assets workflow; only after GitHub accepts that dispatch does it persist the Release asset URL and MIME type in D1.
- `CounterBoard/Voxygen-map-assets` downloads that Release asset, validates it, builds the Deep Zoom preview and WebP tile pyramid, then deploys the generated static files to the `voxygen-map-assets` Cloudflare Worker.
- The Voxygen frontend reads the versioned manifest, preview and tiles from the map-assets Worker. It does not read source images from this repository directly.

## Release contract

The active Release is:

- Tag: `world-map`
- Asset naming pattern: `voxygen-world-map-<timestamp>.<png|jpg|jpeg|webp>`
- Accepted source formats: PNG, JPEG and WebP
- Maximum uploaded source size: 90,000,000 bytes

The main Worker uses these configuration variables:

- `GITHUB_OWNER=CounterBoard`
- `GITHUB_REPO=Voxygen-map-storage`
- `GITHUB_RELEASE_TAG=world-map`

Its `GITHUB_TOKEN` secret needs permission to read the Release and upload/delete Release assets (Contents: write). The separate `MAP_PIPELINE_GITHUB_TOKEN` secret belongs to the main Worker and is used to dispatch the workflow in `Voxygen-map-assets`; it is not a credential for this repository.

The map-assets workflow accepts only a plain HTTPS Release asset URL from this repository and validates the asset path, extension, redirect host and downloaded byte limit before processing. If this repository is made private, configure `MAP_SOURCE_GITHUB_TOKEN` in the map-assets repository with read access to the Release assets.

## Retention

After the map-processing workflow dispatch has been accepted by GitHub and the new source URL/MIME metadata has been persisted in D1, the main Worker removes older image assets from the `world-map` Release when they are more than 48 hours old. Recent assets are retained to give queued processing jobs time to download their source image. The current asset is never selected for cleanup.

If dispatch is rejected, the D1 pointer is not updated and the uploaded source asset may remain in the Release. If dispatch is accepted but the following D1 batch fails, the workflow may continue independently; the cleanup stage is not reached. Do not assume the workflow was canceled or manually delete its source asset while it may still be downloading it.

Do not manually delete the active source asset while a map-processing workflow may still need it. Published previews and tiles are stored separately by `Voxygen-map-assets`; deleting an old source Release asset does not delete already-published map versions.

## What does not belong here

- Application code, frontend assets or Worker handlers.
- Generated Deep Zoom tiles, preview images or the public manifest.
- D1 data or user/territory records.
- Runtime API endpoints.

The Release is the handoff boundary between source upload and map processing. See the [map-assets pipeline documentation](https://github.com/CounterBoard/Voxygen-map-assets) for generation, publication, caching and manifest details, and the [main application](https://github.com/CounterBoard/Voxygen) for the upload API and authorization flow. The main project's [central documentation index](https://github.com/CounterBoard/Voxygen/blob/main/docs/README.md), [architecture map](https://github.com/CounterBoard/Voxygen/blob/main/docs/ARCHITECTURE.md) and [map publication specification](https://github.com/CounterBoard/Voxygen/blob/main/docs/features/WORLD_MAP_PUBLICATION.md) describe how this repository participates in the full Voxygen system.
