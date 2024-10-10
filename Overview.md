Overview of GLUE
----------------

GLUE (Genes Linked by Underlying Evolution) is a flexible software system designed specifically for virus genomics. It provides comprehensive tools for storing, managing, and analyzing genetic data related to infectious agents. By leveraging advanced DNA sequencing technologies, GLUE aims to unlock the wealth of information embedded in molecular sequence data, facilitating comparative analysis of genes and genomes across various viral species.


Unique Features of GLUE
-----------------------

### Separation of Concerns

One of the foundational principles of GLUE is the explicit separation of the software engine from the GLUE projects. The GLUE engine serves as the core software package, while GLUE projects encapsulate datasets and other items related to specific groups of viruses. This separation enhances modularity and allows users to interact with project data through a straightforward programmatic interface. This interface is versatile enough to be utilized not only in traditional bioinformatics pipelines but also in web resources that leverage GLUE.

### Data-Centric Design

GLUE employs a model-driven architecture that defines a comprehensive data schema supporting various virus sequence data resources. Key features include:

-   **Standardized Storage**: All necessary information for sequence processing, including both data and analysis configurations, is stored within a structured relational database. This organization facilitates efficient data retrieval during computational processes.

-   **Simplified Logic Implementation**: The use of standard database mechanisms---such as structured queries, relational joins, paging, and caching---simplifies the implementation of higher-level logic. This uniformity allows for easier validation of referential integrity, query syntax, and data exportation.

-   **Ease of Deployment**: Deploying a GLUE-based resource on a new computer system is straightforward. Users need only to install GLUE and transfer the database contents to ensure that all required data and analysis functionalities are in place.

### Central Role of Alignments

Alignments are critical to the analysis of virus sequence data, yet creating high-quality multiple sequence alignments (MSAs) can be resource-intensive. GLUE places a strong emphasis on MSAs by treating them as first-class data objects, distinct from sequences. This strategy helps streamline the management and analysis processes associated with MSAs.

-   **Efficient MSA Management**: Given the high genetic variation within viral genomes, developing a robust approach to MSA management is essential. GLUE has introduced new software methods to facilitate the creation and refinement of MSAs, minimizing redundant efforts and ensuring that high-quality alignments can be achieved more efficiently.

### Deployment and Integration

GLUE's architecture allows for deployment within standard web servers, exposing its functionalities via web service protocols. This capability enables:

-   **Interactive Public Websites**: Researchers can build public-facing websites that allow users to interact with virus data and analyses, promoting transparency and collaboration in scientific research.

-   **Programmatic Services**: GLUE can be integrated into broader computational infrastructures as part of a microservices architecture, facilitating machine-to-machine interactions and supporting automated workflows in research and clinical settings.

### Future Directions

As the volume of genomic data continues to grow, the importance of robust, well-maintained databases and tools like GLUE will become increasingly evident. The potential for industrializing virus analysis as a service, alongside the monetization of these services, highlights the need for continuous innovation in bioinformatics resources.



### What can GLUE be used for?

1.  **Research Projects**:\
    GLUE provides a powerful framework for managing and analyzing genomic data, enabling researchers to focus on specific biological questions and conduct comparative genomics studies across various viral genomes or other sequence data.

2.  **Websites**:\
    GLUE projects can be developed into interactive, user-friendly web services through the addition of a graphical user interface (GUI). This allows researchers and users to access data, visualizations, and analysis tools in a streamlined manner, enhancing user engagement and accessibility.

3.  **Local Sequence Processing Pipelines**:\
    GLUE can be utilized to create custom local sequence processing pipelines, enabling researchers to automate the analysis of large datasets, perform quality control checks, and implement bioinformatics workflows tailored to specific research needs. These pipelines can include tasks like alignment, variant calling, and annotation.

4.  **Programmatic Public Services**:\
    By exposing its capabilities as web services, GLUE can facilitate automated data retrieval, analysis, and integration, supporting research and clinical workflows that require real-time data processing. This capability allows for seamless interaction with other software and databases, enhancing data interoperability and accessibility.

5.  **Microservices Architecture**:\
    GLUE's deployment within a web server allows it to be integrated into an organization's wider computing infrastructure as part of a microservices software architecture. This modular approach enhances flexibility, scalability, and maintainability in computational environments, especially those handling large-scale genomic data. Each service can be independently developed and deployed, allowing teams to adapt to evolving research needs.

6.  **Educational Tools**:\
    GLUE can be leveraged as an educational resource for teaching bioinformatics and genomics concepts. By providing a platform for students to engage with real genomic data and perform analyses, GLUE can enhance learning outcomes and provide hands-on experience in data science.

7.  **Collaboration Platforms**:\
    GLUE can serve as a collaborative platform where researchers can share data, analyses, and workflows. This fosters interdisciplinary collaboration, allowing teams to combine expertise and resources in tackling complex genomic research questions.

* * * * *