## Overview

Retroviruses are a unique group of RNA viruses that replicate through a process of reverse transcription, integrating their genetic material into the host genome. This integration allows them to persist as proviruses, blurring the line between infectious agents and endogenous elements within the host's genetic material. Retroviruses, such as human immunodeficiency virus (HIV) and human T-lymphotropic virus (HTLV), are best known for their role in causing significant human diseases. However, their study extends beyond traditional virology, as they exist at the interface of infectious agents and genetic elements, reflecting their dual nature as both viruses and molecular components of host genomes. Their capacity for long-term integration enables retroviruses to drive genetic evolution, influencing gene expression and the genomic architecture of host organisms.

This interface between infection and host biology positions retroviruses as a focal point not only in the study of viral pathogenesis but also in understanding fundamental biological processes. Endogenous retroviruses (ERVs), which are the remnants of ancient retroviral infections, comprise a significant portion of vertebrate genomes, contributing to host evolution and playing important roles in immunity, reproduction, and gene regulation. Retroviral research bridges virology and whole-organism biology, providing insights into viral-host co-evolution, the origins of genomic innovations, and the mechanisms underlying viral persistence and immune evasion. The study of retroviruses, therefore, encompasses both their role as pathogens and as long-term genomic elements, making them critical to fields ranging from molecular evolution to cancer biology and gene therapy

Retroviruses have long been the central focus of research in the Gifford Lab, and the motivation for developing GLUE was in large part driven by the need for a systematic approach to organising and analyze endogenous retrovirus (ERV) data. Recognizing the overlap between the techniques required for ERV studies and those used in broader viral analyses, such as genomic epidemiology, informed the design of GLUE. This vision for GLUE embraces the synergy between different areas of virus research, seeking to enable collaborative use of data and analysis techniques across diverse scientific contexts. By fostering a flexible framework for shared methodologies, GLUE facilitates the study of retroviruses in a comparative genomics context, while extending its utility to support broader virology and evolutionary biology investigations.

<br>

* * * * *

## Contents

This page provides a comprehensive list of GLUE projects developed for **retroviruses** in the [Gifford Lab](https://github.com/giffordlabcvr):

-   Lentiviruses: [Lentivirus-GLUE](#Lentivirus-GLUE)
-   Deltaretroviruses: [Deltaretrovirus-GLUE](#Deltaretrovirus-GLUE)
-   Retroviruses (Exogenous & Endogenous): ERVdb: [ERVdb](#ERVdb)
-   Human Endogenous Retroviruses: ERVdb-Homo-sapiens: [HERVdb](#ERVdb)

<br>

* * * * *

## Lentivirus-GLUE


### Background

**Lentivirus-GLUE** is a specialized resource designed to support the  support comparative genomic and evolutionary analysis of lentiviruses. Lentiviruses are complex retroviruses that cause chronic diseases in humans and animals, with HIV being the most well-known example. Their high variability and ability to evade the immune system make them particularly challenging to manage and treat.

### Scope and History

Lentivirus GLUE was first developed as an HIV project, and later expanded to encompass all lentiviruses, including ERVs.

The HIV and primate lentivirus components were developed as part of the research activities of the Centre for HIV RNA Studies (CRNA) from 2017-2022.

The small ruminant lentivirus (SRLV) extension was developed in association with [an investigation into the origin and emergence of pandemic SRLV infection](https://doi.org/10.1093/ve/vead005), published in 2023.

The ERV components were compiled in association with the [discovery of Springhare endogenous lentivirus](https://doi.org/110.1186/s12977-022-00615-2), a lentiviral ERV identified in the genome of a rodent. This study included comprehensive mapping of lentivirus ERVs in published whole genome sequence (WGS) assemblies.

### Features

-   **Comprehensive Genomic Database**: Integrates data from all known lentivirus sequences, including species-specific NCBI extension projects that add all lentivirus sequences in GenBank, providing a robust foundation for comparative genomics research.

-   **Standardized Data Formats**: Ensures consistency and interoperability across analyses by standardizing all genomic data, including sequences, alignments, and annotations.

-   **Relational Data Structure**: Uses GLUE's relational framework to link sequences with complex metadata, allowing rich, context-driven queries and analyses while minimizing manual pre-processing of datasets.

-   **Customizable Comparative Genomics Tools**: Offers tools for conducting customizable genomic analyses, including genotyping (MLCA-based assignment of genotypes and lineages), evolutionary studies, phylogenetic reconstruction, and genome feature comparisons tailored to specific research needs.

-   **Extensible Platform**: Highly adaptable, allowing users to incorporate their own data, annotations, and custom analysis tools into the core system, supporting seamless integration of new information.

-   **Translation Engine**: Models ribosomal frameshifting, supporting accurate translation for all retrovirus species, including lentiviruses, to ensure precise protein-level analysis.

-   **Reproducible Workflows**: Designed to ensure reproducibility, enabling users to save and share their analyses for collaboration and transparent research practices.

### Core Project Overview

| **Property** | Description |
| --- | --- |
| **Scope** | Lentiviruses (genus *Lentivirus*) |
| **Development Period** | 2018-2024 |
| **Lead Developers** | Robert J. Gifford |
| **Main Objectives** | Comparative genomics, Molecular epidemiology |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Offline Project** | **[GitHub](https://github.com/giffordlabcvr/Lentivirus-GLUE)** |
| **Online Access** | None as yet |
| **Status** | Mature. Actively being developed |
| **User Guide** | **[GitHub Wiki](https://github.com/giffordlabcvr/Lentivirus-GLUE/wiki)** |


### Extension Projects

**Lentivirus-GLUE** can be extended with additional layers, openly available via GitHub, including:

  - **[Lentivirus-GLUE-Primates](https://github.com/giffordlabcvr/Lentivirus-GLUE-Primates)**: adds all NCBI sequence data for primate lentiviruses, including HIV-1 and HIV-2.
  - **[Lentivirus-GLUE-SRLV](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV)**: small ruminant lentiviruses (SRLVs), adds all NCBI sequence data plus curated metatdata and analysis logic.
  - **[Lentivirus-GLUE-EIAV](https://github.com/giffordlabcvr/Lentivirus-GLUE-EIAV)**: equine infectious anemia virus (EIAV), adds all NCBI sequence data.
  - **[Lentivirus-GLUE-FIV](https://github.com/giffordlabcvr/Lentivirus-GLUE-FIV)**: feline immunodeficiency viruses (FIVs), adds all NCBI sequence data.
  - **[Lentivirus-GLUE-ERV](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV)**: adds lentivirus sequences that occur as endogenous retroviruses (ERVs).

<br>

* * * * *

## Deltaretrovirus-GLUE

### Background

Deltaretroviruses are a group of retroviruses that primarily infect mammals, including humans. They are characterized by their ability to establish lifelong infections, often leading to severe diseases such as leukemia and lymphoma. Notable deltaretroviruses include Human T-lymphotropic virus type 1 (HTLV-1), which causes adult T-cell leukemia/lymphoma (ATLL), and Bovine Leukemia Virus (BLV), which induces leukemia in cattle.

### Scope and History

**Deltaretrovirus-GLUE** was originally developed to support paleovirological investigations of Deltaretrovirus-derived ERVs. It was later expanded to incorporate all published deltaretrovirus sequences.

### Features

### Core Project Overview

| **Property** | Description |
| --- | --- |
| **Scope** | Deltaretroviruses (genus *Deltaretrovirus*) |
| **Development Period** | 2018-2024 |
| **Lead Developers** | Robert J. Gifford |
| **Main Objectives** | Comparative genomics, Molecular epidemiology |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Offline Project** | **[GitHub](https://github.com/giffordlabcvr/Deltaretrovirus-GLUE)** |
| **Online Access** | None as yet |
| **Status** | Mature. Not currently being developed |
| **User Guide** | None yet |


<br>

* * * * *

## ERVdb

### Background

ERVdb is a GLUE resource for endogenous retroviruses.

### Scope and History


### Features

<br>

* * * * *