## Background 

<img src="images/glue-logo-main.png" align="right" alt="" width="260" />

The vision for GLUE emphasized synergy between different areas of genomics-related virus research, enabling collaborative use of both data and analytical methods across different usage contexts. The projects listed in this section showcase how GLUE can serve as a foundation for development of wide-ranging kinds of genomics resources.

While the majority of GLUE projects in this collection focus on viral genomics, some have been developed for transposons and gene families, illustrating the versatility of GLUE beyond viruses. The virus projects address many of the unusual features of viral genomes, such as circular genomes, segmented genomes, and frameshifting translation mechanisms.

Many of the GLUE projects described here were initially developed to meet specific operational needs or address targeted research questions. However, GLUE’s design structures genomic data and analysis frameworks in a way that promotes adaptability and reusability. GLUE projects that were initially developed for a specialized purpose contain many reusable components, and can provide a robust foundation for developing alternative resources, tools, and databases. 

### How can the GLUE Projects be Used?

-   **Direct Research Use**: GLUE projects offer curated databases featuring pre-collected, annotated sequences, metadata, and ready-made alignments. These resources enable researchers to perform complex bioinformatics analyses without needing to assemble datasets from scratch.

-   **Advanced Tools for Analysis and Integration**: GLUE includes powerful inbuilt tools for analyzing and manipulating curated genomic data, alignments, and phylogenetic trees. It also features modules for seamless integration with external tools, such as BLAST, MAFFT, and RAxML, enhancing its versatility and enabling complex bioinformatics workflows directly within the framework.

-   **Customizable Data Processing Pipelines**: GLUE's command and scripting layer can be used to implement sequence data-processing pipelines. Some GLUE projects include pre-built pipelines for processing sequence data. Among these, applications in genomic epidemiology—such as virus surveillance, variant tracking, and monitoring antiviral drug resistance—demonstrate how GLUE projects support public and animal health initiatives.

-   **Web Resources**: Some GLUE projects provide a web user interface (UI), enabling their deployment as online databases accessible via a browser. For projects without a built-in UI, developers can use existing templates or create custom interfaces to make the data easily accessible online.

-   **Integration into Organizational Infrastructures**: GLUE can be deployed within a standard web server, exposing its functionality via standard web service protocols. This enables seamless machine-to-machine interaction, supporting the development of interactive public websites, programmatic services, or integration into an organization’s computing infrastructure as part of a microservices software architecture. This capability broadens the scope of how GLUE projects can be utilized and scaled in modern computational environments.

-   **Templates for New Resources**: GLUE projects serve as flexible templates that can be adapted to support research on new viruses, transposons, or gene families. Developers looking to build customized genomic resources or public databases can use these projects as a solid foundation for their work.. 

-   **Data Reusability Outside of GLUE**: Adhering to a data-oriented programming philosophy, GLUE projects preserve raw data in a relational structure. This design allows researchers and developers to repurpose the organized data outside of GLUE, providing flexibility for use in other platforms and tools without dependency on the GLUE software framework.

* * * * *

## Projects by Category

Projects have been grouped into categories below. Some projects occur in more than one category, and are listed in each.

> [!WARNING]
> Some GLUE projects with web user interfaces are hosted as online databases and analysis tools by third-party institutions (e.g., universities). While links to these instances are provided, they are hosted and maintained independently of the Gifford Lab, and we cannot ensure their ongoing availability or maintenance.

### [Hepatitis Virus Projects](https://github.com/giffordlabcvr/gluetools/wiki/Hepatitis-Virus-Projects)

-   Hepatitis B Virus: [HBV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Hepatitis-Virus-Projects#HBV-GLUE)
-   Hepatitis C Virus: [HCV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Hepatitis-Virus-Projects#HCV-GLUE)
-   Hepatitis E Virus: [HEV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Hepatitis-Virus-Projects#HEV-GLUE)

### [Arbovirus Projects](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects)

-   Chikungunya virus: [CHIKV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#CHIKV-GLUE)
-   Dengue virus: [Dengue-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#Dengue-GLUE)
-   Yellow fever virus: [YFV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#YFV-GLUE)
-   West Nile virus: [WNV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#WNV-GLUE)
-   Bluetongue virus: [BTV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Animal-Virus-Projects#BTV-GLUE)

### [Respiratory Virus Projects](https://github.com/giffordlabcvr/gluetools/wiki/Respiratory-Virus-Projects)

-   Influenza Viruses: [Flu-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Respiratory-Virus-Projects#Flu-GLUE)
-   SARS-CoV2: [CoV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Respiratory-Virus-Projects#CoV-GLUE)
-   Human Metapneumovirus: [HMPV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Respiratory-Virus-Projects#HMPV-GLUE)

### [Spillover Virus Projects](https://github.com/giffordlabcvr/gluetools/wiki/Spillover-Virus-Projects)

-   Rabies virus: [RABV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Spillover-Virus-Projects#RABV-GLUE)
-   Lassa virus: [Lassa-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Spillover-Virus-Projects#Lassa-GLUE)
-   Influenza Viruses: [Flu-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Respiratory-Virus-Projects#Flu-GLUE)
-   SARS-CoV2: [CoV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Respiratory-Virus-Projects#CoV-GLUE)
-   Chikungunya virus: [CHIKV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#CHIKV-GLUE)
-   Dengue virus: [Dengue-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#Dengue-GLUE)
-   Yellow fever virus: [YFV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#YFV-GLUE)
-   West Nile virus: [WNV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#WNV-GLUE)
-   Zika virus: [Zika-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#Zika-GLUE)

### [Animal Virus Projects](https://github.com/giffordlabcvr/gluetools/wiki/Animal-Virus-Projects)

-   Bluetongue virus: [BTV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Animal-Virus-Projects#BTV-GLUE)
-   Rabies virus: [RABV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Spillover-Virus-Projects#RABV-GLUE)
-   Lassa virus: [Lassa-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Spillover-Virus-Projects#Lassa-GLUE)
-   Small ruminant lentiviruses (SRLVs): [Lentivirus-GLUE-SRLV](https://github.com/giffordlabcvr/gluetools/wiki/Animal-Virus-Projects#Lentivirus-GLUE-SRLV)


### [Virus Diversity Projects](https://github.com/giffordlabcvr/gluetools/wiki/Virus-Diversity-Projects)

-   Parvoviruses: [Parvovirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Virus-Diversity-Projects#Parvovirus-GLUE)
-   Flaviviruses: [Flavivirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Virus-Diversity-Projects#Flavivirus-GLUE)
-   Hepadnaviruses: [Hepadnavirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Virus-Diversity-Projects#Hepadnavirus-GLUE)
-   CRESS DNA viruses: [CRESS-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Virus-Diversity-Projects#CRESS-GLUE)
-   Filoviruses: [Filovirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Virus-Diversity-Projects#Filovirus-GLUE)
-   Lentiviruses: [Lentivirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#Lentivirus-GLUE)
-   Deltaretroviruses: [Deltaretrovirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#Deltaretrovirus-GLUE)
-   Endogenous Retroviruses: [ERVdb](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#ERVdb)

### [Retrovirus and ERV Projects](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects)

-   Lentiviruses: [Lentivirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#Lentivirus-GLUE)
-   Deltaretroviruses: [Deltaretrovirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#Deltaretrovirus-GLUE)
-   Retroviruses: [RVdb](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#RVdb)
-   Endogenous Retroviruses: [ERVdb](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#ERVdb)

### [Paleovirology Projects](https://github.com/giffordlabcvr/gluetools/wiki/Paleovirology-Projects)

-   Parvoviruses: [Parvovirus-GLUE-EVE](https://github.com/giffordlabcvr/gluetools/wiki/Paleovirology-Projects#Parvovirus-GLUE-EVE)
-   Flaviviruses: [Flavivirus-GLUE-EVE](https://github.com/giffordlabcvr/gluetools/wiki/Paleovirology-Projects#Flavivirus-GLUE-EVE)
-   Hepadnaviruses: [Hepadnavirus-GLUE-EVE](https://github.com/giffordlabcvr/gluetools/wiki/Paleovirology-Projects#Hepadnavirus-GLUE-EVE)
-   CRESS DNA viruses: [CRESS-GLUE-EVE](https://github.com/giffordlabcvr/gluetools/wiki/Paleovirology-Projects#CRESS-GLUE-EVE)
-   Filoviruses: [Filovirus-GLUE-EVE](https://github.com/giffordlabcvr/gluetools/wiki/Paleovirology-Projects#Filovirus-GLUE-EVE)
-   Lentiviruses: [Lentivirus-GLUE-ERV](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#Lentivirus-GLUE-ERV)
-   Deltaretroviruses: [Deltaretrovirus-GLUE-ERV](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#Deltaretrovirus-GLUE-ERV)
-   Endogenous Retroviruses: [ERVdb](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#ERVdb)


### [Transposon Projects](https://github.com/giffordlabcvr/gluetools/wiki/Transposon-Projects)

-   Long interspersed nuclear elements: [LINE1-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Transposon-Projects#LINE1-GLUE)

### [Host Gene Projects](https://github.com/giffordlabcvr/gluetools/wiki/Host-Gene-Projects)

-   Interferon Lambda: [IFNL-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Host-Gene-Projects#IFNL-GLUE)


* * * * *

## Alphabetically-Ordered Project List 

1.  Bluetongue virus: [BTV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Animal-Virus-Projects#BTV-GLUE)
2.  Chikungunya virus: [CHIKV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#CHIKV-GLUE)
3.  SARS-CoV2: [CoV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Respiratory-Virus-Projects#CoV-GLUE)
4.  CRESS DNA viruses: [CRESS-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Virus-Diversity-Projects#CRESS-GLUE)
5.  CRESS DNA viruses (EVE): [CRESS-GLUE-EVE](https://github.com/giffordlabcvr/gluetools/wiki/Paleovirology-Projects#CRESS-GLUE-EVE)
6.  Deltaretroviruses: [Deltaretrovirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#Deltaretrovirus-GLUE)
7.  Deltaretroviruses (ERV): [Deltaretrovirus-GLUE-ERV](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#Deltaretrovirus-GLUE-ERV)
8.  Dengue virus: [Dengue-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#Dengue-GLUE)
9.  Endogenous Retroviruses: [ERVdb](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#ERVdb)
10. Filoviruses: [Filovirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Virus-Diversity-Projects#Filovirus-GLUE)
11. Filoviruses (EVE): [Filovirus-GLUE-EVE](https://github.com/giffordlabcvr/gluetools/wiki/Paleovirology-Projects#Filovirus-GLUE-EVE)
12. Flaviviruses: [Flavivirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Virus-Diversity-Projects#Flavivirus-GLUE)
13. Flaviviruses (EVE): [Flavivirus-GLUE-EVE](https://github.com/giffordlabcvr/gluetools/wiki/Paleovirology-Projects#Flavivirus-GLUE-EVE)
14. Hepadnaviruses: [Hepadnavirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Virus-Diversity-Projects#Hepadnavirus-GLUE)
15. Hepadnaviruses (EVE): [Hepadnavirus-GLUE-EVE](https://github.com/giffordlabcvr/gluetools/wiki/Paleovirology-Projects#Hepadnavirus-GLUE-EVE)
16. Hepatitis B Virus: [HBV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Hepatitis-Virus-Projects#HBV-GLUE)
17. Hepatitis C Virus: [HCV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Hepatitis-Virus-Projects#HCV-GLUE)
18. Hepatitis E Virus: [HEV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Hepatitis-Virus-Projects#HEV-GLUE)
19. Human Metapneumovirus: [HMPV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Respiratory-Virus-Projects#HMPV-GLUE)
20. Influenza Viruses: [Flu-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Respiratory-Virus-Projects#Flu-GLUE)
21. Interferon Lambda: [IFNL-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Host-Gene-Projects#IFNL-GLUE)
22. Lassa virus: [Lassa-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Spillover-Virus-Projects#Lassa-GLUE)
23. Lentiviruses: [Lentivirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#Lentivirus-GLUE)
24. Lentiviruses (ERV): [Lentivirus-GLUE-ERV](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#Lentivirus-GLUE-ERV)
25. Long interspersed nuclear elements: [LINE1-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Transposon-Projects#LINE1-GLUE)
26. Parvoviruses: [Parvovirus-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Virus-Diversity-Projects#Parvovirus-GLUE)
27. Parvoviruses (EVE): [Parvovirus-GLUE-EVE](https://github.com/giffordlabcvr/gluetools/wiki/Paleovirology-Projects#Parvovirus-GLUE-EVE)
28. Rabies virus: [RABV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Spillover-Virus-Projects#RABV-GLUE)
29. Retroviruses: [RVdb](https://github.com/giffordlabcvr/gluetools/wiki/Retrovirus-Projects#RVdb)
30. Small ruminant lentiviruses (SRLVs): [Lentivirus-GLUE-SRLV](https://github.com/giffordlabcvr/gluetools/wiki/Animal-Virus-Projects#Lentivirus-GLUE-SRLV)
31. West Nile virus: [WNV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#WNV-GLUE)
32. Yellow fever virus: [YFV-GLUE](https://github.com/giffordlabcvr/gluetools/wiki/Arbovirus-Projects#YFV-GLUE)

* * * * *