# Contents

This page provides a comprehensive list of GLUE projects developed so far. Projects are grouped into subsets as follows:

-   [Arbovirus Projects](#Arbovirus-Projects)
-   [Pandemic Preparedness Projects](#Pandemic-Preparedness-Projects)
-   [Hepatitis Virus Projects](#Hepatitis-Virus-Projects)
-   [Animal Virus Projects](#Animal-Virus-Projects)
-   [Retrovirus Projects](#Retrovirus-Projects)
-   [Virus Family-Level Projects](#Virus-Family-Level-Projects)
-   [Host Gene Projects](#Host-Gene-Projects)


* * * * *

# Arbovirus Projects

## CHIKV-GLUE

CHIKV-GLUE provides a broad foundation for comparative genomics studies of chikungunya virus (CHIKV).
Extension projects developed at **[CERI](https://ceri.org.za/)** focus primarily on the molecular epidemiology aspects of CHIKV genomics.

### Features

-   M49 schema extension (for country/region standardization)
-   Genotyping tools (MLCA-based assignment of genotypes and lineages)
-   Variant calling (AA substitutions)
-   NCBI extension project incorporates all CHIKV sequences in GenBank

### Core Project Overview

| **Property** | Description |
| --- | --- |
| **Development Period** | 2023-2024 |
| **Lead Developers** | Robert J. Gifford |
| **Main Objectives** | Comparative genomics, Genotyping, Molecular epidemiology |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Repository/Access** | Offline only: ([GitHub Link](https://github.com/giffordlabcvr/CHIKV-GLUE)) |
| **Status** | Mature. Actively being developed |

### Extension Projects

-   **NCBI-CHIKV-GLUE**: Adds all GenBank sequences. 


* * * * *

Dengue-GLUE
-----------

Dengue-GLUE provides a broad foundation for comparative genomics studies of dengue virus (DENV). It represents the third flavivirus-focused project family developed so far (the others being HCV-GLUE and Flaviviridae-GLUE). Extension projects developed at **[CERI](https://ceri.org.za/)** focus primarily on the molecular epidemiology aspects of DENV genomics.

### Features

-   M49 schema extension (for country/region standardization)
-   Genotyping tools (MLCA-based assignment of genotypes and lineages)
-   Variant calling (AA substitutions)
-   NCBI extension project incorporates all DENV sequences in GenBank

### Core Project Overview

| **Virus** | Dengue virus (serotypes 1-4) |
| --- | --- |
| **Development Period** | 2023-2024 |
| **Lead Developers** | Robert J. Gifford |
| **Main Objectives** | Comparative genomics, Genotyping, Molecular epidemiology |
| **Data Sources** | NCBI, GISAID |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Repository/Access** | Offline only: ([GitHub Link](https://github.com/giffordlabcvr/Dengue-GLUE)) |
| **Status** | Mature. Actively being developed |

### Extension Projects

-   **NCBI-Dengue-GLUE**: Adds all GenBank sequences. 

* * * * *

YFV-GLUE
-----------

YFV-GLUE provides a broad foundation for comparative genomics studies of yellow fever virus (YFV). It represents the fourth flavivirus-focused project family developed so far. Extension projects developed at **[CERI](https://ceri.org.za/)** focus primarily on the molecular epidemiology aspects of YFV genomics.

### Features

* NCBI extension
* Genotyping

### Features

-   M49 schema extension (for country/region standardization)
-   Genotyping tools (MLCA-based assignment of genotypes and lineages)
-   NCBI extension project incorporates all DENV sequences in GenBank

### Core Project Overview

| **Virus** | Yellow Fever Virus |
| --- | --- |
| **Development Period** | 2023-2024 |
| **Lead Developers** | Robert J. Gifford |
| **Main Objectives** | Comparative genomics, Genotyping, Molecular epidemiology |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Repository/Access** | Offline only: ([GitHub Link](https://github.com/giffordlabcvr/YFV-GLUE)) |
| **Status** | Mature. Actively being developed |

* * * * *

## WNV-GLUE

WNV-GLUE provides a broad foundation for comparative genomics studies of West Nile virus (WNV).
Extension projects developed at **[CERI](https://ceri.org.za/)** focus primarily on the molecular epidemiology aspects of WNV genomics.

### Features

-   M49 schema extension (for country/region standardization)
-   Genotyping tools (MLCA-based assignment of genotypes and lineages)
-   Variant calling (AA substitutions)
-   NCBI extension project incorporates all WNV sequences in GenBank

### Core Project Overview

| **Virus** | West Nile virus (WNV) |
| --- | --- |
| **Development Period** | 2023-2024 |
| **Lead Developers** | Robert J. Gifford |
| **Main Objectives** | Comparative genomics, Genotyping, Molecular epidemiology |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Repository/Access** | Offline only: ([GitHub Link](https://github.com/giffordlabcvr/WNV-GLUE)) |
| **Status** | Mature. Actively being developed |

* * * * *

## Zika-GLUE

Zika-GLUE is currently under construction.




* * * * *

# Hepatitis Virus Projects

## HBV-GLUE

HBV-GLUE is a bioinformatics resource for HBV genome sequence data. A web version has been developed and an instance of this is hosted by the CVR. The web version can be used for basic analysis. An [offline version](http://hbv-glue.cvr.gla.ac.uk/#aboutGlueProject) of the resource can be installed by bioinformaticians and used for more advanced work.

HBV-GLUE was developed from 2016-2019 and was the third GLUE project to be developed at the CVR. It addresses a key challenge to the development of HBV genomics resources: the circular genome. The circular nature of HBV's genome complicates genomic analysis due to varying definitions of the "start" position, leading to inconsistencies in nucleotide numbering across different studies. This lack of standardization makes sequence alignment, mutation mapping, and gene annotation more difficult, especially given the genome's overlapping genes and compact structure. Tools designed for circular genomes and standardized reference sequences help address these issues by providing a common framework for consistent nucleotide numbering and accurate comparisons across datasets. GLUE provides commands for rotating sequences that can address the complications arising from different "start" positions.

### Features

- [HBV-GLUE](https://github.com/giffordlabcvr/HBV-GLUE)
- [Web Instance](http://hbv-glue.cvr.gla.ac.uk/).

### Core Project Overview

| **Virus** | Hepatitis B virus (HBV) |
| --- | --- |
| **Development Period** | 2016-2019 |
| **Lead Developers** | Josh Singer |
| **Main Objectives** | Genotyping, Drug Resistance Analysis |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Repository/Access** | Online: [CVR Website](http://hbv-glue.cvr.gla.ac.uk/), Offline: ([GitHub Link](https://github.com/giffordlabcvr/HBV-GLUE)) |
| **Status** | Mature. Not currently being developed |


### Extension Projects

  - **[NCBI-HBV-GLUE](https://github.com/giffordlabcvr/NCBI-HBV-GLUE)**: extends HBV-GLUE through the incorporation of all HBV sequence data published in NCBI GenBank.
  - **[HBV-DRUG-RESISTANCE ](https://github.com/giffordlabcvr/HBV_DRUG_RESISTANCE)**: a drug resistance-focused extension incorporating an analysis tool that provides genotypic assessment of drug resistance/susceptibility.
  - **[HBV-GLUE-WEB](https://github.com/giffordlabcvr/HBV-GLUE-WEB)**: a web interface that can be used to create a HBV-GLUE web-server.



* * * * *

## HCV-GLUE

HCV-GLUE was developed between 2015 and 2020 in response to an internal need for computational resources to support CVR HCV research. The project led to the implementation of a web-based **[HCV-GLUE resource](http://hcv-glue.cvr.gla.ac.uk/)** that remains hosted by the CVR, although active development has since slowed. HCV-GLUE continues to offer an essential toolset for HCV researchers globally, though it has perhaps been underutilized, possibly due to limited promotion and dissemination.

### Features

- [HCV-GLUE](https://github.com/giffordlabcvr/HCV-GLUE)
- [Web Instance](http://hcv-glue.cvr.gla.ac.uk/).
- Extra project layers - internal collaborations. Collaboration with PHE.
- Genotyping.
- Variant Calling (Resistance)
- Variant Scanning (NaBs project)

### Core Project Overview

| **Virus** | Hepatitis C virus (HCV) |
| --- | --- |
| **Development Period** | 2016-2020 |
| **Lead Developers** | Josh Singer |
| **Main Objectives** | Genotyping, Drug Resistance Analysis, Vaccine Development |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Repository/Access** | Offline only: ([GitHub Link](https://github.com/giffordlabcvr/WNV-GLUE)) |
| **Status** | Mature. Not currently being developed |

* * * * *

## HEV-GLUE

HEV-GLUE was developed at the **University of Glasgow Centre for Virus Research (CVR)** from 2015-2016. HEV was the first test of GLUE.

The project led to the implementation of a web-based **HEV-GLUE resource**, which was hosted by the CVR, but has now been discontinued. 

### Features

- First GLUE project implemented.
- Test basic principles on a reasonably small data set.
- Translation engine.
- Genotyping.

* * * * *

# Pandemic Preparedness Projects

## Flu-GLUE

Influenza viruses.

## CoV-GLUE

Pandemic response project.

## Lassa-GLUE

Never used but somewhat developed GLUE project.

* * * * *

# Virus Family-Level Projects

## Parvovirus-GLUE

## Flavivirus-GLUE

## Hepadnavirus-GLUE

## CRESS-GLUE



# Retrovirus Projects

## ERVdb

* * * * *

## Lentivirus-GLUE

* * * * *





## BTV-GLUE

- Segmented genome
- Merge with pre-existing resources

### RABV-GLUE

Applied uses



# Host Gene Projects

## IFNL-GLUE

First full project build focussed on a host gene.

* * * * *