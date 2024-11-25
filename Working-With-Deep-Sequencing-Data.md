Working with deep sequencing data
---------------------------------

1.  Introduction
2.  The `samReporter` module type
3.  Getting started
4.  Analysing read depth
5.  Analysing nucleotides
6.  Analysing amino acids
7.  Scanning for variations

#### Introduction

Using deep sequencing technologies such as Illumina, it is possible to obtain reads from the viral RNA population revealing the viral genome diversity within a single host. A range of software tools and pipelines can assemble raw deep sequencing reads into [Sequence Alignment Map (SAM)](https://samtools.github.io/hts-specs/SAMv1.pdf) files, or BAM files, their more compact equivalents. The GLUE [samReporter](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter) module type can perform simple analysis on SAM or BAM files, for example translating reads to amino acids with standard codon numbering. In this way GLUE provides a means of analysing this within-host diversity.

#### The `samReporter` module type

To use GLUE's deep sequence data features, you need to create a [samReporter](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter) module. In this tutorial we will use `exampleSamReporter`, which is defined as part of the [example project](http://glue-tools.cvr.gla.ac.uk/#exampleProject) build. For reference, this module's configuration document is shown below. The `samReporter` actually uses [Htsjdk](https://github.com/samtools/htsjdk) to process SAM and BAM files: the `samReaderValidationStringency` option may be set to `SILENT`, `LENIENT` or `STRICT`, controlling how strictly we will require SAM/BAM files to conform to the standard. We will explain the meaning of the various other module configuration options later. To find out more about how GLUE modules work in general, refer to the [module system documentation](http://glue-tools.cvr.gla.ac.uk/modules).