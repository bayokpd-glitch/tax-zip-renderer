# Avatar Tax GitHub Actions Renderer

This repository renders Avatar Tax zip packages on GitHub Actions.

## How to use

1. Create a GitHub Release, for example `v1`.
2. Upload one or more `.zip` packages from your local `zips/` folder to that release.
3. Go to **Actions**.
4. Open **Render Release Zips**.
5. Click **Run workflow**.
6. Enter the release tag, for example `v1`.

The workflow downloads every `.zip` asset from that release, renders each one with Remotion, and uploads the final `.mp4` files back to the same release.

## Zip package format

Each zip must contain:

- `avatar_plan.json`
- `avatar/...` video file referenced by `avatar_plan.json`
- optional `images/...` inserts
- optional `sfx/...` sound effects

Default fallback SFX files are also included in this repo under `public/sfx/`.
