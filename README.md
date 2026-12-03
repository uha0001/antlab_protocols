# Lab Protocols

Working laboratory protocols, method-development notes, and practical guides used in my research.

This repository keeps procedures in one place, makes changes traceable, and reduces reliance on scattered Word documents, screenshots, emails, and lab notes.

**Status:** Work in progress. Protocols are working documents unless explicitly identified as validated. Institutional safety procedures and approved laboratory practices always take precedence.

## Quick links

| Category | Protocol or guide |
| --- | --- |
| Getting started | GitHub guide for lab members (see repository files; link to be confirmed) |
| 3D printing | [Designing and 3D printing ant feeding devices](protocols/Protocol_4_Designing_and_3D_Printing_Ant_Feeding_Devices.md) |
| Dissections | [Venom gland dissection](protocols/venom_gland_dissection.md) |
| RNA | [RNA extraction](protocols/rna_extraction.md) |
| DNA | [CTAB DNA extraction for small ants](protocols/ctab_dna_extraction_small_ants.md) |
| DNA quantification | [Epoch spectrophotometer](protocols/epoch_dna_quantification.md) *(to be added)* |
| DNA quantification | [Qubit dsDNA Broad Range](protocols/qubit_dsdna_br_quantification.md) *(to be added)* |
| Equipment and tools | [Pipette-tip grinder fabrication](protocols/pipette_tip_grinder_fabrication.md) *(to be added)* |

> **Note:** The three Baptiste-derived Markdown protocols are prepared but are not yet in the repository. Their links will work once the files are uploaded to the indicated paths. The current location of the GitHub guide also needs confirmation before linking it here.

## Repository organization

Existing linked protocols are currently referenced directly under `protocols/`. A reorganized category-based structure may be introduced later, but the README should match actual file locations rather than describe folders that have not yet been created.

Suggested categories as the repository expands:

- **Dissections:** venom glands and other tissues; sample preparation and preservation.
- **RNA:** extraction, quality control, and method optimization.
- **DNA:** extraction, concentration, and purity measurements.
- **Equipment and tools:** lab-specific equipment workflows and fabrication guides.
- **3D printing:** feeder designs, print settings, assembly, and biological testing.
- **Getting started:** GitHub and repository-use guidance for lab members.

## Protocol content

A protocol should describe a procedure clearly enough that another lab member can reproduce it. Include the sections relevant to the method:

1. **Purpose** — what the procedure is used for.
2. **Materials and equipment** — instruments, consumables, and software.
3. **Reagents** — solutions, concentrations, and preparation details.
4. **Sample preparation** — species, tissue, sample number, preservation, and storage, where relevant.
5. **Procedure** — steps, volumes, incubation conditions, settings, and timing.
6. **Quality control** — measurements and acceptance criteria.
7. **Notes and troubleshooting** — known limitations, practical advice, and common problems.
8. **Safety considerations** — relevant hazards and required local procedures.
9. **Version history** — major method changes, if useful.

Not every protocol needs every section.

## Naming conventions

Use lowercase filenames with underscores and a `.md` extension:

```text
venom_gland_dissection.md
rna_extraction.md
qubit_dsdna_br_quantification.md
```

Avoid names such as `protocol_final.md`, `protocol_final2.md`, or `protocol_REAL_final.md`. Git already keeps the version history, so the filename itself does not need to suffer.

## Updating a protocol

When modifying a method, record changes to parameters such as:

- sample numbers, species, or tissues;
- reagent concentrations and volumes;
- incubation times and temperatures;
- equipment settings;
- preservation and storage conditions;
- quality-control criteria.

Use a descriptive Git commit message, for example:

```text
Increase venom gland sample size to 30 glands
Update RNA elution volume
Document Qubit dsDNA BR sample dilution
Adjust ant feeder slider geometry
```

For substantial changes, a short version table inside the protocol can help:

| Version | Change |
| --- | --- |
| v1 | Initial working protocol |
| v2 | Updated sample preparation and extraction volume |

## Experimental notes versus protocols

This repository primarily contains **repeatable procedures**. One-off observations, raw results, sample-specific calculations, and temporary experimental notes belong in the relevant lab notebook or data repository rather than in a protocol file.

The goal is simple: someone following a protocol should know what was done, how it was done, and which details have changed.

## Attribution and safety

Record the source of a protocol and distinguish original instructions from local adaptations. The Epoch, Qubit, and pipette-tip grinder protocols were supplied by Baptiste and converted into Markdown for this repository. Where source instructions are incomplete, the Markdown files flag the gaps rather than filling them in without confirmation.

Follow manufacturer instructions, local institutional safety requirements, and approved laboratory practices, particularly for chemicals, open flames, biological material, and specialized equipment.
