## Overview

Respiratory viruses are a diverse group of pathogens that primarily infect the respiratory tract, leading to a range of diseases from mild upper respiratory infections to severe pneumonia. Key respiratory viruses include influenza viruses, respiratory syncytial virus (RSV), coronaviruses (such as SARS-CoV-2), rhinoviruses, and adenoviruses. These viruses are typically transmitted through respiratory droplets, aerosols, or direct contact with contaminated surfaces. The burden of respiratory viral infections is significant, particularly among vulnerable populations, including young children, the elderly, and individuals with underlying health conditions. Seasonal outbreaks and pandemics, such as the COVID-19 pandemic caused by SARS-CoV-2, highlight the potential for respiratory viruses to pose major public health challenges and strain healthcare systems globally.

Effective surveillance, prevention, and treatment strategies are essential for managing respiratory viral infections, while ongoing research is critical to enhance our understanding of respiratory viruses, including their transmission dynamics, pathogenic mechanisms, and the development of novel therapeutics and vaccines. Genomic data has an important role to play in addressing these issues, toward the goal of reducing the impact of respiratory viruses impact on global health.

<br>

* * * * *

## Contents

This page provides a comprehensive list of GLUE projects developed for **respiratory viruses** in the [Gifford Lab](https://github.com/giffordlabcvr):

-   Influenza Viruses: [Flu-GLUE](#Flu-GLUE)
-   SARS-CoV2: [CoV-GLUE](#CoV-GLUE)

<br>

* * * * *

## Flu-GLUE

Flu-GLUE is a sequence-oriented resource for comparative genomic analysis of influenza viruses, developed using the GLUE software framework. It provides a freely accessible, public-facing platform that offers a phylogenetically-structured collection of all publicly available influenza sequence data.

Sequence data are richly annotated with gene features and isolate-associated information. Flu-GLUE also contains reference sequences for all influenzavirus species and subtypes, multiple sequence alignments, and clade defintions for all influenza virus segments.

### Core Project Overview

| **Property** | Value/Description |
| --- | --- |
| **Scope** | Influenzaviruses (Genus *Influenzavirus*) |
| **Development Period** | 2020-Present |
| **Lead Developer** | Robert J. Gifford |
| **Main Objectives** | Comparative Genomics, Epidemiological Monitoring, Variation Analysis |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Offline Project** | **[GitHub Link](https://github.com/giffordlabcvr/Flu-GLUE)** |
| **Status** | Mature. Currently being developed |
| **User Guide** | None yet |

<br>

* * * * *

## CoV-GLUE

CoV-GLUE, enabled by GLUE, was developed during the early stages of the SARS-COV2 pandemic. 

CoV-GLUE, enabled by GLUE, was developed rapidly in response to the COVID-19 pandemic, an online version hosted by the University of Glasgow Centre for Virus Research (CVR) went live on February 5th, 2020.

The aim of CoV-GLUE was supporting rapid deployment of virus analysis resources, assisting researchers in understanding SARS-COV2 sequence variation and its potential functional impacts. The platform allowed users to access and analyze SARS-CoV-2 data through an online interface. CoV-GLUE was also integrated into the COVID-19 Genomics UK (COG-UK) infrastructure, where users could access a broader range of data and functionality via CLIMB, including scriptable tools for accessing both GISAID and COG-UK datasets.

CoV-GLUE's flexibility and early deployment made it indispensable for many research groups and public health efforts during the pandemic's initial phase. However, as the pandemic progressed and the number of sequenced genomes reached into the millions, the platform's architecture struggled to scale efficiently. The limitations in handling such large volumes of data eventually led to a reduction in its utility.

The discontinuation of CoV-GLUE's development was closely tied to the departure of Josh Singer from the CVR, after which the project was no longer actively maintained. Despite its limitations in the later stages of the pandemic, CoV-GLUE played a critical role in early COVID-19 genomic research, especially for managing and analyzing SARS-CoV-2 sequences in the initial stages of the global response.

### Key Features

-   Database of amino acid replacements and coding region indels from pandemic sequences.
-   Users can submit their sequences for analysis, receiving interactive reports with visualizations of phylogenetic classifications and variations, highlighting potential high-impact changes (e.g., primer mismatches).
-   Tracks variation in viral proteins based on SARS-CoV-2 genome data from GISAID.
-   Provides functionality for tracking viral mutations that may impact drug resistance or vaccine escape.

### Core Project Overview

| **Virus** | SARS coronavirus (SARS-COV2) |
| --- | --- |
| **Development Period** | 2019-2022 |
| **Lead Developer** | Josh Singer |
| **Main Objectives** | Variation Analysis |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Offline Project** | **[GitHub Link](https://github.com/giffordlabcvr/COV-GLUE)** |
| **Online Access** | **University of Glasgow CVR, (Discontinued)** |
| **Status** | Mature. Discontinued & not currently being developed |
| **User Guide** | None yet |

<br>

* * * * *
