## Contents

- [Introduction](#introduction)
- [The samReporter module type](#the-samreporter-module-type)
- [Getting started](#getting-started)
- [Analysing read depth](#analysing-read-depth)
- [Analysing nucleotides](#analysing-nucleotides)
- [Analysing amino acids](#analysing-amino-acids)
- [Scanning for variations](#scanning-for-variations)

* * * * *

## Introduction

Using deep sequencing technologies such as Illumina, it is possible to obtain reads from the viral RNA population revealing the viral genome diversity within a single host. A range of software tools and pipelines can assemble raw deep sequencing reads into [Sequence Alignment Map (SAM)](https://samtools.github.io/hts-specs/SAMv1.pdf) files, or BAM files, their more compact equivalents. The GLUE [samReporter](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter) module type can perform simple analysis on SAM or BAM files, for example translating reads to amino acids with standard codon numbering. In this way GLUE provides a means of analysing this within-host diversity.

* * * * *

## The `samReporter` module type

To use GLUE's deep sequence data features, you need to create a [samReporter](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter) module. In this tutorial we will use `exampleSamReporter`, which is defined as part of the [example project](http://glue-tools.cvr.gla.ac.uk/#exampleProject) build. For reference, this module's configuration document is shown below. The `samReporter` actually uses [Htsjdk](https://github.com/samtools/htsjdk) to process SAM and BAM files: the `samReaderValidationStringency` option may be set to `SILENT`, `LENIENT` or `STRICT`, controlling how strictly we will require SAM/BAM files to conform to the standard. We will explain the meaning of the various other module configuration options later. To find out more about how GLUE modules work in general, refer to the [module system documentation](http://glue-tools.cvr.gla.ac.uk/modules).

```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<samReporter>
    <samReaderValidationStringency>SILENT</samReaderValidationStringency>
    <maxLikelihoodPlacerModuleName>exampleMaxLikelihoodPlacer</maxLikelihoodPlacerModuleName>
    <alignerModuleName>exampleCompoundAligner</alignerModuleName>
    <consensusAmbiguityMinReads>5</consensusAmbiguityMinReads>
    <consensusAmbiguityMinProportion>0.05</consensusAmbiguityMinProportion>
    <consensusProduceAmbiguityCodes>true</consensusProduceAmbiguityCodes>
</samReporter>

```

* * * * *

## Getting started

There are a couple of GLUE engine configuration properties you should ensure are set up correctly in your `gluetools-config.xml` file. These are shown below:

```
<gluetools>
	<!-- .... -->
	<properties>
	<!-- .... -->
		<!-- SAM/BAM file processing -->
		<property>
			<name>gluetools.core.sam.temp.dir</name>
			<value>/home/fred/gluetools/tmp/samfiles</value>
		</property>
		<property>
			<name>gluetools.core.sam.cpus</name>
			<value>4</value>
		</property>
	<!-- .... -->
	</properties>
</gluetools>
```

The `gluetools.core.sam.temp.dir` property refers to a directory where various temporary files will be stored. The `gluetools.core.sam.cpus` configures the maximum number of threads which will be used during `samReporter` command operation.

Ensure you have started GLUE in the `exampleProject` directory, and you have built the example project. There is a hepatitis E BAM file `ngsData.bam` in this directory which we will use for illustrating the various `samReporter` commands. Start GLUE and enter project mode, then module mode for the `exampleSamReporter`:

```
Mode path: /
GLUE> project example
OK
Mode path: /project/example
GLUE> module exampleSamReporter
OK
Mode path: /project/example/module/exampleSamReporter
GLUE>

```

* * * * *

## Analysing read depth

We will run the [depth](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter/command/depth) command to analyse the depth of reads within `ngsData.bam` in the ORF1 region of the hepatitis E genome.

```
Mode path: /project/example/module/exampleSamReporter
GLUE> depth -i ngsData.bam -r REF_MASTER_M73218 -f ORF1 -l -t REF_3a_AF082843 -a AL_UNCONSTRAINED

```

The output table looks something like this:

```
+==========+==========+=======+
| samRefNt | relRefNt | depth |
+==========+==========+=======+
| 27       | 28       | 1125  |
| 28       | 29       | 1127  |
| 29       | 30       | 1127  |
| 30       | 31       | 1128  |
| 31       | 32       | 1131  |
| 32       | 33       | 1132  |
| 33       | 34       | 1132  |
| 34       | 35       | 1133  |
| 35       | 36       | 1133  |
| 36       | 37       | 1135  |
| 37       | 38       | 1135  |
| 38       | 39       | 1135  |
| 39       | 40       | 1135  |
| 40       | 41       | 1135  |
| 41       | 42       | 1136  |
+==========+==========+=======+
Rows 1 to 15 of 5082 [F:first, L:last, P:prev, N:next, Q:quit]

```

The `samRefNt` column in the output table refers to the nucleotide coordinate location according to the BAM file's coordinate space. The `depth` column tells us how many reads populate this column with a nucleotide. But what is the meaning of the `relRefNt` column?

One key aspect of the `samReporter` commands is the use of genome features defined on reference sequences within the GLUE project. These provide a meaningful coordinate space for deep sequencing reads. The option `-r REF_MASTER_M73218` in the above command specifies the "master" reference sequence which defines the genome feature we are interested in; we will ultimately map our reads back to this reference sequence. The `-f ORF1` option names the feature (for the command to work, a feature location for ORF1 must be defined on the master reference).

The option `-t REF_3a_AF082843` specifies the "target" reference sequence; a reference sequence within the project which should be closely related to the strain of virus within the input file `ngsData.bam`. The `-l` option directs the `samReporter` to "auto-align" the consensus of the BAM file with the target reference; it will actually use the module `exampleCompoundAligner` (specified in the `exampleSamReporter` configuration) to establish a pairwise alignment between the consensus and the target. Rather than mandating that the BAM file must use a reference sequence present in the project for its coordinate space, the idea here is to allow it to use whatever coordinate space is best for representing the deep sequencing data, including for example *de novo* contigs.

Finally the option `-a AL_UNCONSTRAINED` specifies the "linking" alignment. This is an unconstrained alignment which contains both the target reference and the master reference. Together these options specify a "chain of homologies", mapping the coordinates of each read in the BAM file back to the master reference (see diagram). The `relRefNt` column in the output table tells us the homologous nucleotide position in the master reference `REF_MASTER_M73218`.

<img src="images/homology-chain.png" align="right" alt="">

> The chain of homologies from reads to master reference. 

How did we know to use `REF_3a_AF082843` as the target reference? One way to establish the target reference is to use the [target-reference](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter/command/target-reference) command within the `samReporter` module:

```
Mode path: /project/example/module/exampleSamReporter
GLUE> target-reference -i ngsData.bam

```

This will use the module `exampleMaxLikelihoodPlacer` (specified in the `exampleSamReporter` configuration) to place the consensus of the BAM file within the project's reference phylogeny. It selects as the target reference whichever reference sequence is closest in terms of patristic distance. For convenience, `samReporter` commands such as [depth](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter/command/depth) can optionally take a `-p` option, which replaces both the `-l` and the `-t <targetRefName>` options. The target reference will then be selected during command operation, using maximum-likelihood placement. This makes the command a bit more convenient to enter, but it can then take considerably longer.

* * * * *

## Analysing nucleotides

The [nucleotide](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter/command/nucleotide) command takes very similar arguments but outputs the number of reads with each nucleotide base. In this example we use the `-p` option mentioned above:

```
Mode path: /project/example/module/exampleSamReporter
GLUE> nucleotide -i ngsData.bam -r REF_MASTER_M73218 -f ORF1 -p -a AL_UNCONSTRAINED

```

The output table is similar, but rather than a depth column, there are four columns reporting the number of reads with each base:

```
+==========+==========+============+============+============+============+
| samRefNt | relRefNt | readsWithA | readsWithC | readsWithG | readsWithT |
+==========+==========+============+============+============+============+
| 27       | 28       | 1122       | 1          | 0          | 2          |
| 28       | 29       | 1          | 0          | 1          | 1125       |
| 29       | 30       | 0          | 1          | 1124       | 2          |
| 30       | 31       | 1          | 0          | 1122       | 5          |
| 31       | 32       | 1125       | 2          | 1          | 3          |
| 32       | 33       | 2          | 3          | 1117       | 10         |
| 33       | 34       | 1          | 3          | 1119       | 9          |
| 34       | 35       | 0          | 1133       | 0          | 0          |
| 35       | 36       | 2          | 1127       | 1          | 3          |
| 36       | 37       | 1          | 1132       | 0          | 2          |
| 37       | 38       | 1131       | 4          | 0          | 0          |
| 38       | 39       | 0          | 1135       | 0          | 0          |
| 39       | 40       | 1          | 1130       | 1          | 3          |
| 40       | 41       | 1131       | 2          | 0          | 2          |
| 41       | 42       | 0          | 1          | 1134       | 1          |
+==========+==========+============+============+============+============+
Rows 1 to 15 of 5082 [F:first, L:last, P:prev, N:next, Q:quit]

```

The [nucleotide](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter/command/nucleotide) command, like most other `samReporter` commands, allows you to filter when reads will contribute to the output table. There are three options for this:

-   The `-q 25` option will filter out reads when the Phred base quality is less than 25.
-   The `-g 30` option will filter out reads when the mapping quality is less than 30.
-   The `-d 2000` option will filter out rows of the table where the set of filtered reads contributing to the row is less than 2000.

The `samReporter` has a simple method for generating consensus files from SAM / BAM files, which is used by the [nucleotide-consensus](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter/command/nucleotide-consensus) command, for example like this:

```
Mode path: /project/example/module/exampleSamReporter
GLUE> nucleotide-consensus -i ngsData.bam -o samConsensusSequence.fasta

```

This generates a file `samConsensusSequence.fasta` with one nucleotide character per position in the SAM / BAM file reference space. Three options in the `samReporter` configuration document (shown above) configure how IUPAC ambiguous nucleotide codes are generated within the file.

-   The `consensusProduceAmbiguityCodes` option enables the generation of ambiguity codes (disabled by default).
-   The `consensusAmbiguityMinProportion` option specifies the minimum proportion of reads with a given base at a given position for that base to be incorporated into the ambiguity code at that position.
-   The `consensusAmbiguityMinReads` option specifies the minimum number of reads with a given base for that base to be incorporated.

It may be of interest to feed sections of SAM / BAM files into other forms of analysis. The [export nucleotide-alignment](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter/command/export_nucleotide-alignment) command allows you to extract a section of the SAM/BAM nucleotide alignment and export it to a FASTA file.

* * * * *

## Analysing amino acids

The [amino-acid](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter/command/amino-acid) command allows you to view the SAM / BAM read data in the form of translated amino acid residues. For example:

```
Mode path: /project/example/module/exampleSamReporter
GLUE> amino-acid -i ngsData.bam -r REF_MASTER_M73218 -f ORF1 -c 246 249 -p -a AL_UNCONSTRAINED

```

In this case we have used the optional `-c` to limit the output to the region where codon locations are numbered 246 to 249 on the master reference. Most of the other `samReporter` commands allow this option; there is also an alternative where a region on the master reference is specified by nucleotide positions. The output table of of our command shows that there may be some distinct minor variants at positions 246 and 248:

```
+=========+============+==========+==========+===========+=============+======================+============+
| feature | codonLabel | samRefNt | relRefNt | aminoAcid | readsWithAA | readsWithDifferentAA | pctAaReads |
+=========+============+==========+==========+===========+=============+======================+============+
| ORF1    | 246        | 762      | 763      | V         | 62          | 13                   | 82.67      |
| ORF1    | 246        | 762      | 763      | T         | 11          | 64                   | 14.67      |
| ORF1    | 246        | 762      | 763      | G         | 1           | 74                   | 1.33       |
| ORF1    | 246        | 762      | 763      | F         | 1           | 74                   | 1.33       |
| ORF1    | 247        | 765      | 766      | A         | 1           | 74                   | 1.33       |
| ORF1    | 247        | 765      | 766      | V         | 2           | 73                   | 2.67       |
| ORF1    | 247        | 765      | 766      | G         | 72          | 3                    | 96.00      |
| ORF1    | 248        | 768      | 769      | D         | 57          | 18                   | 76.00      |
| ORF1    | 248        | 768      | 769      | Y         | 1           | 74                   | 1.33       |
| ORF1    | 248        | 768      | 769      | N         | 13          | 62                   | 17.33      |
| ORF1    | 248        | 768      | 769      | H         | 2           | 73                   | 2.67       |
| ORF1    | 248        | 768      | 769      | E         | 2           | 73                   | 2.67       |
| ORF1    | 249        | 771      | 772      | Q         | 3           | 72                   | 4.00       |
| ORF1    | 249        | 771      | 772      | H         | 72          | 3                    | 96.00      |
+=========+============+==========+==========+===========+=============+======================+============+

```

The [codon-triplets](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter/command/codon-triplets) command takes identical arguments to the `amino-acid` command but instead outputs now many reads contain each nucleotide triplet at each codon position.

* * * * *

## Scanning for variations

The [variation scan](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter/command/variation_scan) command allows reads to be scanned for GLUE variations: defined patterns of residues within virus sequences. The [Variations documentation](http://glue-tools.cvr.gla.ac.uk/#variations) explains in detail how these data objects are structured. Make sure the PSAP hepatitis E motif, given as an example in the Variations documentation, has been defined. Then enter this `samReporter` command:

```
Mode path: /project/example/module/exampleSamReporter
GLUE> variation scan -i ngsData.bam -r REF_MASTER_M73218 -f ORF3 -p -a AL_UNCONSTRAINED

```

The BAM file reads will be scanned for the presence of any variations defined within the ORF3 feature location of the master reference. The [variation scan](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/samReporter/command/variation_scan) command also optionally accepts a [whereClause](https://github.com/giffordlabcvr/gluetools/wiki/Querying-the-GLUE-Database) to limit further which variations are scanned for. The result table shows that 32 reads spanned the 96-108 region of ORF3 and contained the PSAP, motif while 5 reads spanned this region and did not contain the motif.

```
+===================+=============+===============+==============+============+=============+===========+
|   referenceName   | featureName | variationName | readsPresent | pctPresent | readsAbsent | pctAbsent |
+===================+=============+===============+==============+============+=============+===========+
| REF_MASTER_M73218 | ORF3        | PSAP          | 32           | 86.49      | 5           | 13.51     |
+===================+=============+===============+==============+============+=============+===========+

```

Note that since this BAM file contains mostly paired-end data, `samReporter` will actually merge the two reads in each pair before scanning the merged read for variations.

* * * * * 