# Accidental Odalisque — Optical Pareidolia (0% AI)

Public provenance and catalog registry for the limited digital photography series **Accidental Odalisque — Optical Pareidolia**.

> **0% Generative AI.** Genuine in-camera optical pareidolia — zero AI generation, inpainting, upscaling, or composite manipulation.

![Accidental Odalisque — Optical Pareidolia (0% AI) low-resolution watermarked preview](coa/preview.jpg)

<sub>Low-resolution watermarked preview (960×720, metadata stripped). Master files and personal Certificates of Authenticity are delivered privately outside Git.</sub>

## About the Work

What appears here was neither staged, drawn, nor generated. On **December 9, 2026**, under natural mixed ambient light and a low grazing beam, two ordinary marks on a real tabletop resolved into an unexpected figure — a genuine moment of **optical pareidolia**.

The project started without a plan, simply to see what a chance discovery like this can turn into — and whether it can grow beyond a passing curiosity into tangible support for those who need it.

- **Date of capture:** December 9, 2026
- **Lighting & capture conditions:** Natural mixed ambient light (window daylight + grow-light fill) combined with low-output tangential grazing illumination (15–60 lm, **Nitecore EDC23**) across the tabletop plane to reveal natural surface relief.
- **Processing:** Non-generative RAW tonal development only (exposure/contrast adjustment); **0% AI generation, inpainting, or upscaling**.
- **Physical source:** The uncropped master `.dng` clearly shows the surrounding section of the actual tabletop where the figure naturally emerged. That area is currently sealed and protected from wear, moisture, and air; **once the initial 5 digital editions are claimed, the physical tabletop fragment itself will be cut and framed as the original physical artifact.**
- **Anonymous release:** Published anonymously. This registry is the sole public index of verified listings.

## Purpose

**100% of proceeds** go directly to humanitarian aid and volunteers supporting **Kharkiv, Ukraine**, through vetted organizations proven in supporting active units and children. The receiving account of an actively operating organization is linked at the time each sale settles.

## Edition Structure & Multi-Platform Catalog

This repository is the **single public index** for the strictly limited run of **7 numbered digital editions (`01/07–07/07`)**:

- **Public Release (`01/07–05/07`):** **5 numbered digital editions** at **EUR 250** each, released gradually across different platforms as each listing goes live.
- **Future Reserve (`06/07`):** Held back and scheduled for release several years from now.
- **Master Archive (`07/07`):** Permanently retained in the project archive.

Unannounced or pending platforms are intentionally omitted until accepted and live.

| Edition | CoA ID | Group | Channel | Status | Price | Link |
|---|---|---|---|---|---|---|
| `01/07` | `CoA_01of07` | Public Release | Gumroad | Available | EUR 250 | [View on Gumroad](https://driftamba.gumroad.com/l/accidental-odalisque-01-07) |
| `02/07` | `CoA_02of07` | Public Release | TBD | Pending listing | EUR 250 | — |
| `03/07` | `CoA_03of07` | Public Release | TBD | Pending listing | EUR 250 | — |
| `04/07` | `CoA_04of07` | Public Release | TBD | Pending listing | EUR 250 | — |
| `05/07` | `CoA_05of07` | Public Release | TBD | Pending listing | EUR 250 | — |
| `06/07` | `CoA_06of07` | Future Reserve | Reserve | Held (future release) | — | — |
| `07/07` | `CoA_07of07` | Master Archive | Archive | Permanently retained | — | — |

## What Is Included (Delivered Outside Git)

Each claimed edition package is delivered privately upon purchase on the official platform and includes:

1. **Master `.dng` file** (uncropped, showing the surrounding section of the actual tabletop)
2. **16-bit `.tif` file**
3. **Numbered PDF Certificate of Authenticity (CoA)** (`CoA_01of07–CoA_07of07`)
4. **`sha256_registry.txt`** file for cryptographic integrity verification

## How to Acquire

1. Select an edition marked **Available** in the catalog above and open its verified marketplace link (currently **Edition `01/07`:** https://driftamba.gumroad.com/l/accidental-odalisque-01-07).
2. Complete checkout directly through that platform.
3. Receive your complete edition package privately **outside Git**.

## Guarantees & Privacy

- **0% Generative AI:** No AI generation, inpainting, upscaling, or composite manipulation.
- **Strictly Limited Run:** 7 numbered editions total (`01/07–05/07` public, `06/07` future reserve, `07/07` master archive).
- **Cryptographic Integrity:** Each private package includes a `sha256_registry.txt` verification file (no private hashes are published in this repository).
- **Verified Links Only:** Only approved, live marketplace listings are listed here.
- **Buyer Privacy:** Master files, private certificates, hashes, and buyer personal data are never stored in Git.

## Repository Structure

```text
.
├── .gitignore
├── README.md
├── registry/
│   └── editions.json             # Machine-readable catalog (01/07–07/07)
├── coa/
│   ├── preview.jpg               # Watermarked low-res preview (no metadata)
│   └── registry.html             # Standalone static HTML catalog (no external JS)
└── infra/
    └── compose.example.yml       # Optional static preview via nginx:alpine
```

## Static Preview (Optional)

Serve [`coa/registry.html`](coa/registry.html) locally in read-only mode:

```bash
docker compose -f infra/compose.example.yml up -d
```
