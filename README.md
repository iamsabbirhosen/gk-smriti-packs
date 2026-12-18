# GK Smriti content packs

Content packs that the GK Smriti app downloads from its "অফলাইন প্যাক" page.
The layout copies the app's API (`/v1/content/manifest` and
`/v1/content/packs/{id}/{version}`). The app reads them from
`https://raw.githubusercontent.com/iamsabbirhosen/gk-smriti-packs/main/v1`.

Made with `pnpm packs:static --out <this folder> --version <n>` in the gk-app repository.
Everything here is dummy test content, not real facts.
