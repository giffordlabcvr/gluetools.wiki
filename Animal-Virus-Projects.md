## Overview

Animal viruses encompass a diverse array of pathogens that infect wildlife and livestock, leading to significant health impacts, economic losses, and challenges in veterinary medicine and wildlife conservation. This category includes various virus families, such as Herpesviridae, Paramyxoviridae, and Orthomyxoviridae, which cause diseases in domesticated animals like cattle, pigs, and poultry, as well as in wildlife species. Notable examples include foot-and-mouth disease virus (FMDV) and Rinderpest virus in ungulates. The transmission of these viruses often occurs through direct contact, contaminated environments, or vectors, with wildlife acting as reservoirs for some pathogens, facilitating cross-species transmission and introducing diseases into livestock populations.

The impact of animal viruses on public health, food security, and biodiversity is substantial. Outbreaks of viral diseases can lead to severe economic repercussions in the agriculture sector, with implications for livestock production, trade, and food supply. Additionally, some animal viruses, such as zoonotic viruses, have the potential to spill over into human populations, posing emerging infectious disease risks. Effective surveillance, vaccination, and biosecurity measures are crucial for managing animal viral diseases, with ongoing research focusing on understanding virus-host interactions, transmission dynamics, and the development of vaccines and therapeutics. By addressing these challenges, public health and veterinary initiatives can mitigate the impact of animal viruses on wildlife and livestock, ultimately contributing to global health security and agricultural sustainability.

Despite the significant impact of animal viruses on agriculture, wildlife, and public health, many of these viruses receive relatively little research attention and funding. As a result, genomics resources for numerous animal viruses remain limited, hindering effective surveillance and control efforts. GLUE addresses this gap by offering a flexible platform that can rapidly establish robust genomic databases and analysis tools for any chosen virus. This adaptability enables researchers to develop tailored resources, supporting the study of under-researched animal viruses and advancing our understanding of their transmission, evolution, and control.

<br>

* * * * *

## Contents

This page lists **animal virus**-focused GLUE projects developed in the [Gifford lab](https://github.com/giffordlabcvr).
These include resources developed for:

-   Bluetongue virus: [BTV-GLUE](#BTV-GLUE)

<br>

* * * * *

## BTV-GLUE

### Background

Bluetongue virus (BTV) is a double-stranded RNA virus from the Reoviridae family that causes bluetongue disease, primarily affecting domestic and wild ruminants like sheep, cattle, and goats. Transmitted by biting midges (Culicoides species), BTV can lead to severe disease, especially in sheep, characterized by fever, swelling, and cyanosis of the tongue, resulting in high mortality rates. While cattle and goats often show subclinical infections, the economic impact of BTV outbreaks is significant due to livestock losses, trade restrictions, and veterinary costs.

BTV's genome consists of 10 RNA segments, encoding structural and non-structural proteins, and the virus's segmented nature allows for genetic reassortment, leading to the emergence of new strains. With over 27 known serotypes and the potential for reassortment, developing effective vaccines is challenging. Current control measures include vaccination, vector control, and movement restrictions. Research efforts focus on improving vaccines that target multiple serotypes and understanding the virus's transmission dynamics, particularly its interactions with insect vectors.

### Scope & History

BTV-GLUE, developed at the University of Glasgow's Centre for Virus Research (CVR), is a bioinformatics resource designed to facilitate the study of BTV biology and evolution. The database integrates curated sequences from NCBI, reference isolates, and metadata, along with genome feature annotations, multiple sequence alignments, and phylogenetic trees. BTV-GLUE also includes an automated genotyping tool for all BTV segments, supporting both online and offline use as a toolkit for researchers. This resource aims to support the BTV research community in adopting a unified nomenclature and advancing studies on BTV strain properties and epidemiology.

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
