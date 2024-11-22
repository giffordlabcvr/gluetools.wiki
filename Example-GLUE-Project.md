GLUE Example Project: Hepatitis E Virus (HEV)
=============================================

<img src="images/glue-example.png" align="right" alt="" width="280"/>

In GLUE, a **project** is a self-contained package containing data and analysis functions related to a specific set of virus sequences. This example project, based on Hepatitis E Virus (HEV), illustrates many of GLUE's key features.

HEV is an important cause of viral hepatitis, primarily transmitted through the fecal-oral route, especially in regions with inadequate sanitation. It is a member of the Hepeviridae family and has four main genotypes, with genotypes 1 and 2 typically associated with outbreaks in developing countries, while genotypes 3 and 4 are linked to zoonotic transmission in developed countries.

Symptoms of HEV infection include fatigue, jaundice, abdominal pain, and loss of appetite, with most cases resolving spontaneously. However, the virus can lead to severe complications, particularly in pregnant women, and chronic infection may occur in immunocompromised individuals.

* * * * *


## Overview

1.  [Download and Unpack](#1-download-and-unpack)
2.  [Build the Project](#2-build-the-project)
3.  [What's in the Example Project?](#3-whats-in-the-example-project)
4.  [Next Steps](#4-next-steps)

* * * * *

## 1\. Download and Unpack

GLUE projects conventionally store their files in dedicated directories inside the `gluetools/projects` directory.

> [!NOTE]
> If you are using **Docker-based GLUE**, the example project is already unzipped in your container filesystem. Skip to [Build the Project](#build-the-project).

If you are using **Native GLUE**, download the example project zip file from the [GLUE Download Page](http://glue-tools.cvr.gla.ac.uk/#download) and unzip it into `gluetools/projects`.

### Command Example:

```
$ cd /home/fred/gluetools/projects
$ unzip exampleProject-1.1.113.zip
```
Start an interactive GLUE session within the `exampleProject` directory:

```
$ cd /home/fred/gluetools/projects/exampleProject
$ gluetools.sh

```

* * * * *

## 2\. Build the Project

In GLUE, a project is archived as a set of files. To use it, you must **build** the project, which involves running commands to load project data and analysis configurations into the database.

### Steps to Build:

1.  Start a GLUE interactive session.
2.  Execute the [`run file`](http://glue-tools.cvr.gla.ac.uk/#/nonModeCommands/command/run_file) command on the file `exampleProject.glue`, which serves as the **master build file**.

### Command Example:


```
GLUE version 1.1.113
Mode path: /
GLUE> run file exampleProject.glue
...
```

#### Troubleshooting:

-   If the build reports errors (e.g., with BLAST+, MAFFT, or RAxML integrations), check the [installation instructions](http://glue-tools.cvr.gla.ac.uk/#installation).
-   If unresolved, raise a question on the [GLUE Support Forum](https://groups.google.com/forum/#!forum/glue-support).

A successful build ends with the output:

```
...
OK
Mode path: /
GLUE>
```


* * * * *

## 3\. What's in the Example Project?

After building, the project becomes a basic resource for storing and analyzing HEV sequences. Key elements include:

#### **Reference Sequences and Reference Alignment**

-   **Sequences**: GenBank XML sequences are stored in `ncbi-refseqs`. This includes sequence L08816, used to define genome feature locations.
-   **Reference Sequences**: `ncbi-refseqs` are designated [ReferenceSequences](http://glue-tools.cvr.gla.ac.uk/#coreSchema#ReferenceSequences) as per [Smith et al., 2016](http://glue-tools.cvr.gla.ac.uk/10.1099/jgv.0.000393).
-   **Genome Features**: Includes three ORFs and seven sub-domains of ORF1. Features from L08816 are transferred to other references via the `inherit feature-location` command.
-   **Alignment**: Sequences are stored in an [unconstrained alignment](http://glue-tools.cvr.gla.ac.uk/#alignments#unconstrainedAlignments).

#### **Alignment Tree and Genotyping**

-   **Constrained Alignments**: Defined for HEV genotypes and subtypes, based on [ReferenceSequences](http://glue-tools.cvr.gla.ac.uk/#coreSchema#ReferenceSequences).
-   **Alignment Tree**: Links constrained alignments, with internal node homologies derived from the unconstrained alignment.
-   **Phylogenetic Tree**: Generated using RAxML and imported into the alignment tree.
-   **Clade Assignment**: Maximum-likelihood Clade Assignment modules allow genotype and subtype identification.

#### **Sequence Database**

-   **Metadata Fields**: Extensions include sequence length, collection year, host species, and country of origin (based on UN M.49 standard).
-   **Example Sequences**: Includes `ncbi-hev-examples` (10 GenBank XML sequences) and `fasta-hev-examples` (10 FASTA sequences).
-   **Metadata Population**:
    -   GenBank XML metadata is loaded using `genbankXmlPopulator`.
    -   FASTA metadata is loaded using `textFilePopulator`.
-   **Genotyping**: Example sequences are genotyped and added to the appropriate tip alignment in the alignment tree.

* * * * *

### **4\. Next Steps**

Explore the [Command Line Interpreter](https://github.com/giffordlabcvr/gluetools/wiki/Command-Line-Interpreter) tutorial to learn how to query the GLUE project and run analyses.