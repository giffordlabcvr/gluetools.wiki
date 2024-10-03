## Contents

This page provides a comprehensive list of GLUE projects so far developed for **retroviruses**:

-   Endogenous Retroviruses: ERVdb: [ERVdb](#ERVdb)
-   Lentiviruses: [Lentivirus-GLUE](#Lentivirus-GLUE)
-   Deltaretroviruses: [Deltaretrovirus-GLUE](#Deltaretrovirus-GLUE)
-   Feline Leukemia Virus: [FeLV-GLUE](#FeLV-GLUE)

* * * * *

## ERVdb

ERVdb is a GLUE resource for endogenous retroviruses.


* * * * *

## Lentivirus-GLUE

**Lentivirus-GLUE** is a specialized resource designed to support the  support comparative genomic and evolutionary analysis of lentiviruses. Lentiviruses are complex retroviruses that cause chronic diseases in humans and animals, with HIV being the most well-known example. Their high variability and ability to evade the immune system make them particularly challenging to manage and treat.

### Features

-   Translation engine that models ribosomal frameshifting for all retrovirus species
-   Genotyping tools (MLCA-based assignment of genotypes and lineages)
-   Species-specific NCBI extension projects add all lentivirus sequences in GenBank



### Core Project Overview

| **Property** | Description |
| --- | --- |
| **Development Period** | 2018-2024 |
| **Lead Developers** | Robert J. Gifford |
| **Main Objectives** | Comparative genomics, Molecular epidemiology |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Repository/Access** | Offline only: ([GitHub Link](https://github.com/giffordlabcvr/Lentivirus-GLUE)) |
| **Status** | Mature. Actively being developed |

### Extension Projects

**Lentivirus-GLUE** can be extended with additional layers, openly available via GitHub, including:

  - **[Lentivirus-GLUE-Primates](https://github.com/giffordlabcvr/Lentivirus-GLUE-Primates)**: adds all NCBI sequence data for primate lentiviruses, including HIV-1 and HIV-2.
  - **[Lentivirus-GLUE-SRLV](https://github.com/giffordlabcvr/Lentivirus-GLUE-SRLV)**: small ruminant lentiviruses (SRLVs), adds all NCBI sequence data plus curated metatdata and analysis logic.
  - **[Lentivirus-GLUE-EIAV](https://github.com/giffordlabcvr/Lentivirus-GLUE-EIAV)**: equine infectious anemia virus (EIAV), adds all NCBI sequence data.
  - **[Lentivirus-GLUE-FIV](https://github.com/giffordlabcvr/Lentivirus-GLUE-FIV)**: feline immunodeficiency viruses (FIVs), adds all NCBI sequence data.
  - **[Lentivirus-GLUE-ERV](https://github.com/giffordlabcvr/Lentivirus-GLUE-ERV)**: adds lentivirus sequences that occur as endogenous retroviruses (ERVs).

* * * * *


## Deltaretrovirus-GLUE

Deltaretrovirus-GLUE is a sequence-oriented resource for comparative genomic analysis of deltaretroviruses (family *Retroviridae*, genus *Deltaretrovirus*), developed using the **[GLUE](https://github.com/giffordlabcvr/gluetools)** software framework. 


* * * * *


## FeLV-GLUE

FeLV-GLUE is a sequence-oriented resource for comparative genomic analysis of feline leukemia virus (FeLV), developed using the **[GLUE](https://github.com/giffordlabcvr/gluetools)** software framework. 


* * * * *