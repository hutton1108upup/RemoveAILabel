# Remove AI Label

**Live Web App:** [https://removeailabel.app/](https://removeailabel.app/)

A privacy-first, browser-based image metadata inspector and cleaner for checking and stripping supported AI-related metadata—including embedded **C2PA Content Credentials (JUMBF)**, **AI-related XMP/IPTC `DigitalSourceType` tags**, and **PNG generation prompt/workflow chunks**—without uploading images to a server or re-encoding JPEG/PNG pixels.

## Live Tools & Guides

- **Main Tool (AI Tag Remover):** [removeailabel.app](https://removeailabel.app/)
- **AI Metadata Remover (C2PA, XMP & Optional Privacy EXIF):** [removeailabel.app/ai-metadata-remover/](https://removeailabel.app/ai-metadata-remover/)
- **AI Metadata Checker (Read-Only 7-Point Inspection):** [removeailabel.app/ai-metadata-checker/](https://removeailabel.app/ai-metadata-checker/)
- **iPhone HEIC Metadata Remover (Local HEIC to Clean JPG):** [removeailabel.app/heic-metadata-remover/](https://removeailabel.app/heic-metadata-remover/)
- **C2PA Content Credentials Guide:** [removeailabel.app/c2pa-ai-label/](https://removeailabel.app/c2pa-ai-label/)
- **Platform & Generator Guides:** [Instagram AI Info](https://removeailabel.app/instagram-ai-info/) · [ChatGPT Image AI Label](https://removeailabel.app/chatgpt-image-ai-label/) · [Gemini & SynthID Boundary](https://removeailabel.app/gemini-ai-label/) · [All Guides](https://removeailabel.app/guides/)

## Key Features

- **100% Client-Side Processing:** Runs locally in a browser Web Worker using `@contentauth/c2pa-web` (WASM) and deterministic binary container parsers. Selected files never leave the user's device.
- **Lossless JPEG & PNG Cleanup:** Strips supported metadata segments without re-encoding image pixels, keeping resolution, ICC color profiles, and image orientation intact.
- **Two Cleanup Modes:**
  - **AI Labels Only (Default):** Removes embedded C2PA manifests, confirmed AI XMP/IPTC fields, and prompt/workflow chunks while preserving camera EXIF.
  - **Full Privacy Clean:** Also removes GPS coordinates, camera/device identifiers, and capture timestamps.
- **iPhone HEIC Support:** Converts `.heic` / `.heif` photos locally in the browser to clean JPG.
- **Transparent Scope:** Clearly documents what file-level cleanup cannot change (imperceptible pixel watermarks such as Google SynthID, cloud-hosted credentials, or already-published social posts).

## Tech Stack

- **Framework:** Next.js 16 (Static Export) + React 19 + TypeScript
- **Metadata & Verification:** `@contentauth/c2pa-web` (WASM), custom JPEG/PNG/WebP binary inspectors, `fflate` (ZIP batch download)
- **Testing:** Vitest + Playwright

## Local Development

```bash
npm install
npm run dev
```

Build static export & run tests:

```bash
npm run build
npm test
```

## License

See repository settings and [Terms of Use](https://removeailabel.app/terms/) / [Privacy Policy](https://removeailabel.app/privacy/).
