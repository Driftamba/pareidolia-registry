# Accidental Odalisque — Optical Pareidolia (0% AI)

Public provenance and catalog registry for the limited digital photography series **Accidental Odalisque — Optical Pareidolia**.

> **0% Generative AI.** Every frame originates from a genuine in-camera optical pareidolia capture under mixed ambient light with Nitecore EDC23 grazing fill (15–60 lm), followed by non-generative RAW development only.

![Accidental Odalisque — Optical Pareidolia (0% AI) low-resolution watermarked preview](coa/preview.jpg)

<sub>Low-resolution watermarked preview (960×720, metadata stripped). Master files and personal Certificates of Authenticity are delivered privately outside Git.</sub>

## Purpose

Net proceeds support **humanitarian aid and volunteers in Kharkiv, Ukraine**.

## About the Work & Story

What you see is real and completely unscripted: **two accidental stains on a countertop** — incidental food residue of unknown origin — caught in a moment of **optical pareidolia**.

- **Born out of nowhere:** The project started spontaneously as an honest experiment to see what a chance everyday visual metamorphosis can grow into — along the way, even introducing the word *pareidolia* itself. Some viewers see it with serious curiosity, others with humor; both reactions are part of the work.
- **Documented capture (`0% AI`):** Photographed directly in camera using mixed ambient light and grazing illumination from a **Nitecore EDC23** flashlight (15–60 lm), with non-generative RAW development only. The shooting process showing the flashlight lighting is documented separately.
- **Preserved physical origin:** The countertop fragment is currently **sealed and protected from moisture, air, and mechanical damage**. If the editions and certificates are sold, the **original countertop will be preserved** intact as the physical source artifact.

## Purpose & Humanitarian Allocation

Net proceeds are directed toward **humanitarian aid in Kharkiv, Ukraine**. A shortlist of organizations **already proven in practice** — supporting active units and children — is maintained outside this repo; whichever vetted organization is actively operating at the moment each sale settles will have its receiving account linked on the platform.

## Multi-Platform Catalog & Release Plan

This repository serves as the **single public index** for the strictly limited run of **7 numbered digital editions (`01/07–07/07`)**:

- **Public sale allocation:** **5 editions** are planned for gradual public release across different platforms as each listing goes live.
- **Reserve allocation:** **2 editions** are currently held in reserve and may be released publicly at a later date (any future release will be announced and linked here).

Unannounced or pending platforms are intentionally omitted until accepted and live.

## Editions Catalog

| Edition | CoA ID | Channel | Status | Price | Link |
|---|---|---|---|---|---|
| `01/07` | `CoA_01of07` | Gumroad | Available | EUR 250 | [View on Gumroad](https://driftamba.gumroad.com/l/accidental-odalisque-01-07) |
| `02/07` | `CoA_02of07` | TBD | Pending listing | TBD | — |
| `03/07` | `CoA_03of07` | TBD | Pending listing | TBD | — |
| `04/07` | `CoA_04of07` | TBD | Pending listing | TBD | — |
| `05/07` | `CoA_05of07` | TBD | Pending listing | TBD | — |
| `06/07` | `CoA_06of07` | TBD | Pending listing | TBD | — |
| `07/07` | `CoA_07of07` | TBD | Pending listing | TBD | — |

## How to Acquire

1. Select an edition marked **Available** in the catalog above and open its verified marketplace link (currently **Edition `01/07`:** https://driftamba.gumroad.com/l/accidental-odalisque-01-07).
2. Complete checkout directly through that platform.
3. Upon purchase, delivery of the **master digital file** and your **personal Certificate of Authenticity (CoA)** is handled privately **outside Git**.

## Guarantees & Authenticity

- **0% Generative AI:** Captured directly in camera using mixed ambient light and Nitecore EDC23 grazing fill (15–60 lm), with non-generative RAW development only.
- **Strictly Limited Run:** Only **7 numbered editions (`01/07–07/07`)** exist in this series (5 planned for public sale, 2 held in reserve with the option of later public release).
- **Individual CoA:** Each numbered edition has its own private Certificate of Authenticity (`CoA_01of07–CoA_07of07`), issued outside Git upon acquisition.
- **Verified Links Only:** Only approved, live marketplace listings are published in this registry.
- **Buyer Privacy & Security:** Master files (DNG / TIF / PSD / RAW), private certificates, and buyer personal data are never stored in this repository.
- **Humanitarian Purpose:** Net proceeds support humanitarian aid and volunteers in Kharkiv, Ukraine.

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
