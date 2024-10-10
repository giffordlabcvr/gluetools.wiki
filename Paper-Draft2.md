Abstract
--------

GLUE (Genes Linked by Underlying Evolution) is an integrated software toolkit designed to facilitate the storage, management, and analysis of viral genomic data. As advances in DNA sequencing technologies have transformed our understanding of viruses, GLUE aims to unlock the wealth of information embedded in molecular sequence data. This paper outlines the key features of GLUE, its architecture, and its utility in various research contexts, emphasizing the importance of pathogen-specific databases for advancing our understanding of viral evolution and epidemiology.

Introduction
------------

Revolutionary advances in DNA sequencing technology have transformed our understanding of viruses. With the ability to generate vast amounts of genomic data quickly and affordably, researchers can now explore virus populations in near real-time. This rapid accumulation of sequence data supports a variety of applications, including clinical diagnostics, vaccine development, and epidemiological surveillance.

However, while the potential of these data is immense, effectively leveraging them poses significant challenges. The complexity of viral genomes, particularly their rapid evolution and diversity, necessitates specialized systems that can efficiently manage and analyze this information. GLUE addresses these needs by providing a robust framework for the development and maintenance of virus genome data resources.

Features of GLUE
----------------

### Project Structure

GLUE projects are constructed using a native command layer to create bespoke MySQL databases. These databases are not merely repositories of sequence data; they also map the semantic links between various data items, such as the relationships between specific sequences, genome features, and multiple sequence alignment (MSA) segments (see Fig. S1, Fig. S2). By establishing these connections, GLUE allows for more meaningful analyses, facilitating a deeper understanding of viral biology.

Projects can function as local, stand-alone tools or serve as the foundation for the development of genome analysis-based reporting tools, potentially benefiting human and animal health sectors, as seen in examples like HCV-GLUE and RABV-GLUE.

### Lightweight and Expandable Design

To maintain a lightweight approach, base projects for each family-level resource contain only a single reference genome for each species. This design enables researchers to quickly set up and utilize the framework without being overwhelmed by excessive data. However, GLUE projects can be readily expanded to focus on analysis at the species level, with tutorials included to demonstrate this capability effectively.

GLUE is designed to be versatile, allowing installation on all commonly used computing platforms. Furthermore, it is fully containerized via Docker, which simplifies deployment and ensures consistent functionality across different environments.

### Separation of Concerns: Engine vs. Project

One of the fundamental principles of GLUE is the clear separation between the GLUE software package---the "engine"---and GLUE projects that capture datasets and related items for specific groups of viruses. This separation is crucial for maintaining modularity and simplifying user interactions.

GLUE projects adhere to a **data-oriented programming (DOP)** paradigm, which maintains an explicit distinction between code and data. By treating data as immutable and separating code from data, DOP reduces complexity and promotes reusability. This approach directly addresses issues of complexity and scale, making GLUE a powerful tool for a wide range of bioinformatics applications.

### Layering of Projects

GLUE projects can be loaded into the GLUE engine, enabling interaction with project data through a simple programmatic interface. This interface is versatile enough for use in conventional bioinformatics pipelines and in web resources based on GLUE. The value contained within GLUE projects can be leveraged across diverse computing contexts.

To facilitate interoperability, GLUE relies on a minimal set of mature, high-quality, cross-platform software components. It supports various data import/export formats and includes powerful scripting and command-line capabilities for seamless integration into broader bioinformatics environments.

### Central Role of Alignments

Alignments are pivotal in virus sequence data analysis, and GLUE places a strong emphasis on these high-value resources. The GLUE core data schema organizes sequence data along evolutionary lines, capturing nucleotide data alongside essential associated items such as alignments, genome annotations, clade/genotype definitions, and motifs.

By constraining alignments to standard reference sequences, GLUE enables the representation of these alignments in a standardized data format. This design allows for the recovery of raw (unaligned) sequences and downstream modifications of the alignment. The approach is advantageous because it permits the deployment of pairwise alignment algorithms, which are significantly faster for large datasets compared to methods that generate MSAs by aligning many sequences simultaneously.

### Translation Engine

A notable feature of GLUE is its **translation engine**, which facilitates the virtual translation of coding domains from virus genomes. This capability is crucial for interpreting viral genome data and allows for the modeling of protein expression. While translating coding domains is straightforward for many viruses, complexities arise in others due to transcriptional and post-transcriptional phenomena.

For instance, in the case of the Ebola virus, transcriptional editing in the glycoprotein (GP) region presents challenges, as does RNA splicing observed in the tat protein of HIV-1. To address these complexities within GLUE, the **Feature** and **FeatureLocation** object types can be extended in the core schema to allow for the specification of transcriptional editing, RNA splicing, and other phenomena in accordance with experimentally observed molecular processes. This enhancement ensures that GLUE remains adaptable and can accurately model the intricacies of viral protein expression.

### Extensibility and Adaptability

GLUE provides a domain-specific language that supports the development of virus sequence projects and various analytical capabilities. Projects may be augmented with auxiliary datasets and analysis logic within the GLUE environment, allowing researchers to customize functionality based on their specific needs. This adaptability ensures that GLUE can accommodate the unique requirements of different virus families while maintaining a standardized framework for analysis.

### Data-Centric Design

At its core, GLUE features a data-centric, model-driven architecture that defines a comprehensive data schema and a set of functions to support diverse virus sequence data resources. All information necessary for sequence processing---both data and analysis configurations---is stored in a standard relational database structured according to this schema. This design simplifies the implementation of higher-level logic and allows for efficient retrieval of information during computations.

### Applications in Virus Genomics

The GLUE framework supports the development of both online and offline virus sequence data resources. By employing standard technologies such as MySQL and JSON, GLUE facilitates the integration of virus sequence data with other relevant information, enhancing the overall utility of the resources. This framework is designed to streamline the rapid development of bespoke analysis projects, with applications spanning from vaccine development to the surveillance and control of viral diseases.

### Addressing MSA Challenges

Many analyses of virus sequence data require generating a MSA that represents homology among a set of sequences. The reliability and accuracy of these analyses depend critically on the quality of the underlying MSA. In virus populations, where genetic diversity is often high, confidently inferring homology can be challenging. For example, intense sequencing of HIV-1 envelope genes reveals that hypervariable regions can complicate the identification of homologous sites.

GLUE's structured approach to alignments mitigates these challenges by simplifying the incorporation of new sequences and allowing for visual inspection of alignments. It also addresses the issue of bridging nucleotide and protein levels, which can be problematic for coding sequences due to frameshifts that disrupt direct translation.

Conclusion
----------

GLUE represents a transformative approach to managing and analyzing viral genomic data, providing a standardized and flexible framework that addresses the unique challenges of virus genomics. By leveraging its modular architecture, clear separation of concerns, data-centric design, and specialized features such as the translation engine, GLUE equips researchers with the tools necessary to advance our understanding of viral evolution and enhance public health monitoring efforts. The potential for ongoing collaboration and integration within the scientific community further enhances the capabilities of GLUE as a vital resource in viral research.