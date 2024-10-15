## Overview

Animal viruses encompass a diverse array of pathogens that infect wildlife and livestock, leading to significant health impacts, economic losses, and challenges in veterinary medicine and wildlife conservation. This category includes various virus families, such as Herpesviridae, Paramyxoviridae, and Orthomyxoviridae, which cause diseases in domesticated animals like cattle, pigs, and poultry, as well as in wildlife species. Notable examples include foot-and-mouth disease virus (FMDV) in cloven-hoofed animals, and rabies virus in mammals. The transmission of these viruses often occurs through direct contact, contaminated environments, or vectors, with wildlife acting as reservoirs for some pathogens, facilitating cross-species transmission and introducing diseases into livestock populations.

The impact of animal viruses on public health, food security, and biodiversity is substantial. Outbreaks of viral diseases can lead to severe economic repercussions in the agriculture sector, with implications for livestock production, trade, and food supply. Additionally, some animal viruses, such as zoonotic viruses, have the potential to spill over into human populations, posing emerging infectious disease risks. Effective surveillance, vaccination, and biosecurity measures are crucial for managing animal viral diseases, with ongoing research focusing on understanding virus-host interactions, transmission dynamics, and the development of vaccines and therapeutics. By addressing these challenges, public health and veterinary initiatives can mitigate the impact of animal viruses on wildlife and livestock, ultimately contributing to global health security and agricultural sustainability.

<br>

* * * * *

## Contents

This page lists **animal virus**-focused GLUE projects developed in the [Gifford lab](https://github.com/giffordlabcvr).
These include resources developed for:

-   Rabies virus: [RABV-GLUE](#RABV-GLUE)
-   Bluetongue virus: [BTV-GLUE](#BTV-GLUE)

<br>

* * * * *

## RABV-GLUE



### Background

Rabies virus (RABV) is a neglected zoonotic disease that causes around 59,000 human deaths each year, with a near 100% mortality rate after the onset of symptoms. The virus is a member of the *Lyssavirus* genus, within the *Rhabdoviridae* family, which is characterised by a single stranded, negative-sense RNA genome.

Infection with RABV can occur in all species of mammal, but up to 99% of human rabies cases arise from bites from infected domestic dogs. Vaccinating dogs to interrupt transmission is therefore paramount, and a major focus of the 'Zero by 30' global strategy to eliminate human deaths from dog-mediated rabies by 2030.

RABV-GLUE is a data-centric bioinformatics resource which organises RABV genome sequence data along evolutionary lines. RABV-GLUE aims to leverage new and existing RABV sequences in order to improve our understanding of the epidemiology and pathology of RABV.


### Features

-   An [analysis tool](http://rabv-glue.cvr.gla.ac.uk/#rabvFastaAnalysis) providing genotyping, analysis and visualisation of submitted FASTA sequences.
-   A database of RABV [sequences](http://rabv-glue.cvr.gla.ac.uk/#/project/alignment/AL_MASTER) and metadata from NCBI, updated daily and arranged into major and minor [clades](http://rabv-glue.cvr.gla.ac.uk/#/project/alignment).
-   Pre-built multiple-sequence alignments of NCBI sequences, which may be downloaded in user-defined sections.
    

### Core Project Overview

| **Virus** | Rabies virus (RABV) |
| --- | --- |
| **Development Period** | 2016-2022 |
| **Developers** | Josh Singer, Robert J Gifford |
| **Main Objectives** | Genotyping, Drug Resistance Analysis |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Offline Project** | **[GitHub](https://github.com/giffordlabcvr/RABV-GLUE)** |
| **Online Access** | **[University of Glasgow CVR](http://rabv-glue.cvr.gla.ac.uk/)** |
| **Status** | Mature. Not currently being developed |

### Extension Projects

-   **[NCBI-RABV-GLUE](https://github.com/giffordlabcvr/NCBI-RABV-GLUE)**: Adds all GenBank sequences. 

<br>

* * * * * 

## BTV-GLUE

### Background

Bluetongue virus (BTV) is a non-enveloped, double-stranded RNA virus from the *Reoviridae* family, and it is the causative agent of bluetongue disease, primarily affecting domestic and wild ruminants, particularly sheep. The virus is transmitted by biting midges (*Culicoides* species), which serve as vectors in the spread of the disease. Bluetongue disease is characterized by fever, excessive salivation, swelling of the face and tongue, and cyanosis of the tongue, which can turn blue in severe cases, giving the virus its name. While cattle and goats often experience subclinical infections, sheep are more severely affected, with high mortality rates in susceptible breeds. Bluetongue outbreaks can lead to significant economic losses due to livestock morbidity, mortality, and trade restrictions.

BTV has a segmented genome composed of 10 double-stranded RNA segments, which encode seven structural and four non-structural proteins. Its segmented nature allows for genetic reassortment, contributing to the emergence of new strains. There are over 25 known serotypes of BTV, complicating the development of vaccines and control measures. The virus does not infect humans, but its transmission and impact on livestock are of major veterinary and economic concern. Control strategies focus on vaccination of livestock, vector control, and movement restrictions in outbreak areas. Ongoing research aims to develop better vaccines, including those that can protect against multiple serotypes, and to improve understanding of BTV's transmission dynamics and its interactions with its insect vectors.

### Features

-   A database of BTV [sequences](http://btv-glue.cvr.gla.ac.uk/#/project/sequence) linked to [isolates](http://btv-glue.cvr.gla.ac.uk/#/project/isolate), with curated metadata.
-   An [analysis tool](http://btv-glue.cvr.gla.ac.uk/#/btvFastaAnalysis) providing genotyping, and visualisation of submitted segment 2 sequences.
-   Pre-built multiple sequence alignments for all 10 segments, which may be downloaded in user-defined sections.\
    Use the [clade tree](http://btv-glue.cvr.gla.ac.uk/#/project/alignment) to select a clade such as [Segment 2, Genotype 4B](http://btv-glue.cvr.gla.ac.uk/#/project/alignment/AL_S2_GGrA_Gt4B). Then under the Download button select "Alignment".

### Core Project Overview

| **Virus** | Bluetongue virus (BTV) |
| --- | --- |
| **Development Period** | 2016-2020 |
| **Lead Developer** | Josh Singer |
| **Main Objectives** | Genotyping, Drug Resistance Analysis |
| **Data Sources** | NCBI |
| **Associated Tools** | BLAST+, MAFFT, RAXML |
| **Offline Project** | **[GitHub](https://github.com/giffordlabcvr/BTV-GLUE)** |
| **Online Access** | **[University of Glasgow CVR](http://btv-glue.cvr.gla.ac.uk/)** |
| **Status** | Mature. Not currently being developed |

<br>

* * * * *
