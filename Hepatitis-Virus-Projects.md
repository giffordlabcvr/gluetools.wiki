# Contents

This page provides a comprehensive list of GLUE projects developed for viruses that cause hepatitis in humans:

-   Hepatitis B Virus: [HBV-GLUE](#HBV-GLUE)
-   Hepatitis C Virus: [HCV-GLUE](#HCV-GLUE)
-   Hepatitis E Virus: [HEV-GLUE](#HEV-GLUE)

* * * * *

## HBV-GLUE

HBV-GLUE is a bioinformatics resource for HBV genome sequence data. A web version has been developed and an instance of this is hosted by the CVR. The web version can be used for basic analysis. An [offline version](http://hbv-glue.cvr.gla.ac.uk/#aboutGlueProject) of the resource can be installed by bioinformaticians and used for more advanced work.

HBV-GLUE was developed from 2016-2019 and was the third GLUE project to be developed at the CVR. It addresses a key challenge to the development of HBV genomics resources: the **circular genome**. 

The circular nature of HBV's genome complicates genomic analysis due to varying definitions of the "start" position, leading to inconsistencies in nucleotide numbering across different studies. This lack of standardization makes sequence alignment, mutation mapping, and gene annotation more difficult, especially given the genome's overlapping genes and compact structure. Tools designed for circular genomes and standardized reference sequences help address these issues by providing a common framework for consistent nucleotide numbering and accurate comparisons across datasets. GLUE provides commands for rotating sequences that can address the complications arising from different "start" positions.

### Features

-   A database of HBV sequences and metadata from NCBI, updated daily and arranged into [clades](http://hbv-glue.cvr.gla.ac.uk/#/project/alignment) (genotypes, subgenotypes).
-   Pre-built, comprehensive multiple-sequence alignments of NCBI sequences, which may be downloaded in user-defined sections.
-   An [analysis tool](http://hbv-glue.cvr.gla.ac.uk/#hbvFastaAnalysis) providing phylogenetic genotyping and visualisation of submitted FASTA sequences.
-   A rich set of bioinformatic functions for exploring the dataset and processing HBV sequence data privately.
-   Tools for the analysis of deep sequencing data (SAM/BAM files).

### Core Project Overview

| **Virus** | Hepatitis B virus (HBV) |
| --- | --- |
| **Development Period** | 2016-2019 |
| **Lead Developer** | Josh Singer |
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

HCV-GLUE was developed between 2015 and 2020 in response to an internal need for computational resources to support CVR HCV research. The project led to the implementation of a web-based **[HCV-GLUE resource](http://hcv-glue.cvr.gla.ac.uk/)** that remains hosted by the CVR, although active development has now slowed. HCV-GLUE continues to offer an essential toolset for HCV researchers globally, though it has perhaps been underutilized, possibly due to limited promotion and dissemination.

### Features

-   A database of HCV sequences and metadata from NCBI, updated daily and arranged into [clades](http://hcv-glue.cvr.gla.ac.uk/#/project/alignment) (genotypes, subtypes).
-   Pre-built multiple-sequence alignments of NCBI sequences, which may be downloaded in user-defined sections.
-   A database of [DAA-resistant polymorphisms](http://hcv-glue.cvr.gla.ac.uk/#/project/rap), developed in collaboration with the [Virus Reference Department at Public Health England](https://www.gov.uk/government/collections/virus-reference-department-vrd) (now the [UK Health Security Agency](https://www.gov.uk/government/organisations/uk-health-security-agency)).
-   An [analysis tool](http://hcv-glue.cvr.gla.ac.uk/#hcvFastaAnalysis) providing genotyping, drug resistance analysis and visualisation of submitted FASTA sequences ([example generated report](http://hcv-glue.cvr.gla.ac.uk/exampleReports/resistanceGeno1.html?hcvGlueVersion=0.1.69)).
-   A rich set of bioinformatic functions for exploring the dataset.
-   Tools for the analysis of NGS sequences (SAM/BAM files) including drug resistance analysis ([example generated report](http://hcv-glue.cvr.gla.ac.uk/exampleReports/ngsData.html?hcvGlueVersion=0.1.69)).
-   **GLUE Framework Integration**: Built on the GLUE software framework, HCV-GLUE offers an extensible platform for efficient, standardized, and reproducible computational genomic analysis of HCV.
-   **Phylogenetic Structure**: The data in HCV-GLUE is organized in a phylogenetically-structured manner, allowing users to explore evolutionary relationships easily.
-   **Automated Updates**: HCV-GLUE provides an automatically-updated collection of HCV sequence data, ensuring users have access to the latest information for their analyses.
-   **Rich Annotations**: Annotated reference sequences enable detailed and rigorous comparative genomic analysis related to conservation, adaptation, structural context, and genotype-to-phenotype associations.
-   **Automated Genotyping**: HCV-GLUE can perform automated genotyping of HCV sequences (including subgenomic sequences) using GLUE's maximum likelihood clade assignment (MLCA) algorithm, as described [here](https://doi.org/10.1186/s12859-018-2459-9).
-   **Web user interface**: The web user interface that supports online browsing of the HCV-GLUE sequence database, and provides web access to an in-built sequence analysis tool (provides genotyping, analysis and visualisation of submitted FASTA sequences).
-   **Exploratory and operational**: The GLUE framework allows sequence-based resources to be used for exploratory work in a research setting, as well as operational work in a public or animal health setting. For example, HCV-GLUE can be used to [faciliate HCV research](https://doi.org/10.3389/fimmu.2018.01470), or to generate standardised sequence analysis reports (e.g. [drug resistance analysis](http://hcv-glue.cvr.gla.ac.uk/exampleReports/ngsData.html)). 

### Core Project Overview

| **Virus** | Hepatitis C virus (HCV) |
| --- | --- |
| **Development Period** | 2016-2020 |
| **Developers** | Josh Singer, Robert J. Gifford|
| **Main Objectives** | Genotyping, Drug Resistance Analysis, Vaccine Development |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Repository/Access** | Online: [CVR Website](http://hcv-glue.cvr.gla.ac.uk/), Offline: ([GitHub Link](https://github.com/giffordlabcvr/HCV-GLUE)) |
| **Status** | Mature. Not currently being developed |

HCV-GLUE can be extended with additional layers, openly available via GitHub, including:

  - **[NCBI-HCV-GLUE](https://github.com/giffordlabcvr/NCBI-HCV-GLUE)**: extends HCV-GLUE through the incorporation of all HCV sequence data published in NCBI GenBank.
  - **[PHE-HCV-DRUG-RESISTANCE](https://github.com/giffordlabcvr/PHE-HCV-DRUG-RESISTANCE)**: a drug resistance-focused extension incorporating an analysis tool that provides genotypic assessment of drug resistance/susceptibility.
  - **[HCV-NABS](https://github.com/giffordlabcvr/HCV-NABS)**: an extension for analysing neutralising antibody binding sites in HCV.

* * * * *

## HEV-GLUE

Hepatitis E virus (HEV) was the first virus for which the GLUE software framework was used to create a dedicated resource.

HEV-GLUE was developed at the **University of Glasgow Centre for Virus Research (CVR)** from 2015-2016. 

The project led to the implementation of a web-based **HEV-GLUE resource**, which was hosted by the CVR, but has now been discontinued. 

### Features

- First GLUE project implemented.
- Test basic principles on a reasonably small data set.
- Translation engine.
- Genotyping.

* * * * *
