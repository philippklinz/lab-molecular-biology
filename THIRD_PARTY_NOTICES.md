# Third-party sources and notices

## Modern Objectivity

- Source: https://github.com/philippklinz/modern-objectivity-style
- Licence: GNU GPL version 2 only, GPL-2.0-only.
- The eight chapter pages retain their unchanged root `modern-objectivity.css`, previously pinned to source `c6af71a8688b9001313d19a642e8f308fa463280`.
- The overview's `vendor/modern-objectivity-overview/modern-objectivity.css` is an exact copy of `starter/modern-objectivity.css` at commit `18a78bc5509bf8407600e87c19b5825fbc6cbf63`. Overview-specific adaptations are in `overview.css`.
- Component references: Learning Labs header at `561fa6acb0b1d154a1f6acd54b314dbb7a405107` and Abiogenesis overview at `926d3e97118791d96196dd6465a4809bd68c440e`, both GPL-2.0-only. These are local copies; no cross-repository runtime dependency is introduced.

## Liberation web fonts

- Files: `vendor/modern-objectivity-overview/fonts/liberation/`.
- Source: https://github.com/philippklinz/LiberationFontsWeb at commit `991e89ba225875d100b5bc4048626e8b6ac93927`, copied via the style kit above.
- Families: Liberation Sans, Serif and Mono; Latin and Latin Extended subsets, regular, italic, bold and bold italic.
- Licence: SIL Open Font License 1.1. The full `LICENSE` and `AUTHORS` notices are included.
- Font binaries are unchanged. The CSS registrations have been reduced to the listed families and subsets; `PROVENANCE.json` records the selection and hashes of the included files. Additional writing systems will need their appropriate upstream subsets.
- All fonts are local WOFF2 resources. There is no font CDN or external font request.

## Three.js in the existing 3D chapter

`01_dna_rna.html` retains its existing CDN import of Three.js 0.170.0:
https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js

- Source: https://github.com/mrdoob/three.js/tree/r170
- Licence: MIT; https://github.com/mrdoob/three.js/blob/r170/LICENSE
- This dependency is not bundled or newly introduced by the overview update. The 3D chapter needs internet access and WebGL. The overview makes no external runtime requests.

## Scientific references and illustrations

The overview links to these NHGRI educational resources for gene expression and RNA:

- https://www.genome.gov/genetics-glossary/Gene-Expression
- https://www.genome.gov/about-genomics/educational-resources/fact-sheets/ribonucleic-acid-fact-sheet

Their texts and images are not bundled. Their inclusion does not imply endorsement or an official translation.

The new identity mark and schematic SVG illustrations are original project graphics under GPL-2.0-only. They are not atomistic molecular structures. The gene-expression schematic concerns protein-coding genes and omits RNA processing and protein folding; other RNAs have functions of their own. The existing chapter models remain unchanged.
