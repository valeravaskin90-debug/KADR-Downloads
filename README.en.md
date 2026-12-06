![KADR — from a brief to a part in KOMPAS-3D](images/banner-en.png)

# KADR Downloads

**[Download for Windows x64 · ZIP, 28.6 MB](https://github.com/valeravaskin90-debug/KADR-Downloads/releases/download/kadr-preview-2026.12.06/KADR-Preview-Windows-x64.zip)**

[All releases](https://github.com/valeravaskin90-debug/KADR-Downloads/releases) · [Development roadmap](ROADMAP.md#development-roadmap) · [Русский](README.md) · [Logo and posters](BRAND.md)

KADR is a local assistant for KOMPAS-3D by **vasky**. Describe a part in Russian, review the interpreted dimensions, and approve the build. Optionally connect a local Qwen model through Ollama for free-form requests. The resulting model can be edited in KOMPAS-3D.

[![KADR roadmap: released Preview, full KOMPAS-3D workflow, general-purpose modeling and KADR Studio](images/roadmap-en.png)](ROADMAP.md#development-roadmap)

## First launch

1. Extract the entire ZIP and run `KADR.exe`. Python is bundled.
2. For modeling, start a separately installed copy of KOMPAS-3D with a suitable license.
3. For AI, install [Ollama](https://ollama.com/download/windows), run `ollama pull qwen3:8b`, then restart KADR.

![Dimensioned profile of the three-step reference shaft](images/shaft-reference.png)

## Free Preview status

| Check | Result |
|---|---|
| ZIP and startup | The app opened from a separate extracted folder |
| Core tests | 550 passed, 2 skipped |
| Hole dimensions | Bolt-circle diameter can be mistaken for hole count. Review parameters before building |
| Native CAD and live Qwen | The full workflow was not requalified for this build |
| Drawing import | PDF import and bundled OCR are unavailable in this build |

The ZIP and SHA-256 checksum are available under [release assets](https://github.com/valeravaskin90-debug/KADR-Downloads/releases/tag/kadr-preview-2026.12.06). All rights to KADR are reserved by the project owner.
