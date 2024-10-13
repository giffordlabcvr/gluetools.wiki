Module type reference
---------------------

#### Module types for working with sequences in FASTA format

| Module type | Description |
| --- | --- |
| [fastaExporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/fastaExporter) | Exports nucleotide data from a set of Sequence objects to a FASTA file |
| [fastaImporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/fastaImporter) | Imports nucleotide data from a FASTA file, creating a set of Sequence objects |
| [fastaProteinExporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/fastaProteinExporter) | Exports amino acid data from ReferenceSequence or AlignmentMember objects to a FASTA file |
| [fastaSequenceReporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/fastaSequenceReporter) | Provides commands for protein translation and Variation scanning on FASTA nucleotide files |
| [fastaUtility](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/fastaUtility) | Provides various commands to the scripting layer for processing FASTA data |

#### Module types for working with tabular data

| Module type | Description |
| --- | --- |
| [tabularUtility](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/tabularUtility) | Provides facilities to the scripting layer for loading and saving tabular data |
| [textFilePopulator](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/textFilePopulator) | Populates auxiliary fields and links in the Sequence table from tabular data files |

#### Module types for working with NCBI / GenBank sequence data

| Module type | Description |
| --- | --- |
| [gbSubmisisonGenerator](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/gbSubmisisonGenerator) | Generates .sqn Genbank submission files from stored GLUE sequences |
| [genbankXmlPopulator](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/genbankXmlPopulator) | Extracts data from Sequences in GenBank XML format, transforms it and uses it to populate fields and relational links |
| [ncbiImporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/ncbiImporter) | Downloads sequence data from NCBI, via the eUtils interface |

#### Module types for computing alignments

| Module type | Description |
| --- | --- |
| [blastAligner](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/blastAligner) | Derives pairwise homologies using nucleotide BLAST |
| [codonAwareBlastAligner](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/codonAwareBlastAligner) | Derives pairwise homologies using codon-aware BLAST |
| [compoundAligner](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/compoundAligner) | Derives a pairwise homology using a combination of aligner types |
| [mafftAligner](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/mafftAligner) | Runs external MAFFT program to populate or extend an unconstrained Alignment |

#### Module types for importing/exporting alignments

| Module type | Description |
| --- | --- |
| [alignmentColumnsSelector](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/alignmentColumnsSelector) | Filter applied to an alignment which selects columns based on feature locations or specific coordinates |
| [blastFastaAlignmentImporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/blastFastaAlignmentImporter) | Imports a nucleotide alignment from a FASTA file, using BLAST to identify correct Sequence coordinates |
| [blastProteinFastaAlignmentImporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/blastProteinFastaAlignmentImporter) | Imports a protein alignment from a FASTA file as a nucleotide alignment, using a codon-aware BLAST to identify correct Sequence coordinates. |
| [fastaAlignmentExporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/fastaAlignmentExporter) | Exports nucleotide alignments to a FASTA file |
| [fastaAlignmentImporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/fastaAlignmentImporter) | Imports a nucleotide alignment from a FASTA file |
| [fastaProteinAlignmentExporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/fastaProteinAlignmentExporter) | Exports protein alignments to a FASTA file |
| [strictFastaAlignmentImporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/strictFastaAlignmentImporter) | Strict import of a nucleotide alignment from a FASTA file |

#### Module types for generating consensus sequences

| Module type | Description |
| --- | --- |
| [aminoAcidConsensusGenerator](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/aminoAcidConsensusGenerator) | Produces a consensus amino acid sequence based on a configurable AlignmentMember set |
| [nucleotideConsensusGenerator](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/nucleotideConsensusGenerator) | Produces a consensus nucleotide sequence based on a configurable AlignmentMember set |

#### Module types for working with phylogenetics

| Module type | Description |
| --- | --- |
| [cdHitEstRunner](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/cdHitEstRunner) | Uses CD-HIT EST to quickly generate clusters of similar sequences |
| [clusterPickerRunner](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/clusterPickerRunner) | Binding to software for identifying supported clusters within a tree |
| [figTreeAnnotationExporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/figTreeAnnotationExporter) | Generates annotation files from project data, suitable for use in FigTree |
| [maxLikelihoodGenotyper](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/maxLikelihoodGenotyper) | Runs the neighbour-weighting phase of the maximum-likelihood clade assignment method |
| [maxLikelihoodPlacer](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/maxLikelihoodPlacer) | Runs the alignment and placement phases of the maximum-likelihood clade assignment methods |
| [nexusExporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/nexusExporter) | Generates Nexus files from project data, suitable for use in FigTree |
| [phyloExporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/phyloExporter) | Exports a phylogenetic tree stored as auxiliary data in Alignment tree nodes |
| [phyloImporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/phyloImporter) | Imports a phylogenetic tree to be stored as auxiliary data in alignment nodes |
| [phyloUtility](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/phyloUtility) | Provides various operations on phylogenetic trees |
| [raxmlPhylogenyGenerator](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/raxmlPhylogenyGenerator) | Uses RAxML to generate a phylogenetic tree from a project Alignment |
| [treeTransformer](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/treeTransformer) | Renames leaf nodes in a Newick file |

#### Module types for general-purpose scripting

| Module type | Description |
| --- | --- |
| [ecmaFunctionInvoker](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/ecmaFunctionInvoker) | Encapsulates arbitrary GLUE logic implemented using JavaScript programs |
| [freemarkerDocTransformer](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/freemarkerDocTransformer) | Transforms an input GLUE command document into an output byte array (e.g. html) |
| [freemarkerObjectRenderer](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/freemarkerObjectRenderer) | Uses FreeMarker to query data begining from a specific object, to assemble a JSON or XML document |
| [freemarkerTextToGlueTransformer](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/freemarkerTextToGlueTransformer) | Uses FreeMarker to generate GLUE commands from a tabular input file |
| [textToQueryTransformer](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/textToQueryTransformer) | Transforms data extracted from a text string into a GLUE object query |

#### Module types for working with deep sequencing data

| Module type | Description |
| --- | --- |
| [samFileGenerator](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/samFileGenerator) | Generates a SAM/BAM file with known characteristics, for validation purposes |
| [samReporter](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/samReporter) | Provides various commands for analysing deep sequencing data in SAM/BAM files |

#### Module types for working with variations

| Module type | Description |
| --- | --- |
| [variationFrequenciesGenerator](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/variationFrequenciesGenerator) | Generates varAlmtNote objects based on the frequency of the variation within the alignment |

#### Module types for working with protein translation

| Module type | Description |
| --- | --- |
| [translationModifier](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/translationModifier) | Specifies how certain nucleotide locations are modified before protein translation, e.g. ribosomal slippage or RNA editing |

#### Visualisation module types

| Module type | Description |
| --- | --- |
| [treeVisualiser](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/treeVisualiser) | Renders GLUE command document tree into a command document form with many visualisation calculations already performed |
| [visualisationUtility](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/visualisationUtility) | Renders project data in forms appropriate for visualisation |

#### Module types for fine-grained amino acid analysis

| Module type | Description |
| --- | --- |
| [grantham1974DistanceCalculator](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/grantham1974DistanceCalculator) | Calculation of amino acid distance based on Grantham, 1974 |
| [hanada2006ReplacementClassifier](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/hanada2006ReplacementClassifier) | Classification of single amino acid replacements based on 3 alternative classification schemes |
| [miyata1979DistanceCalculator](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/miyata1979DistanceCalculator) | Calculation of amino acid distance based on Miyata, 1979 |

#### Module types for remote system access

| Module type | Description |
| --- | --- |
| [httpRunner](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/httpRunner) | Runs HTTP requests |

#### Other module types

| Module type | Description |
| --- | --- |
| [alignmentBasedSequenceMerger](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/alignmentBasedSequenceMerger) | Creates sequences from alignments, by assigning alignment members to mutually-exclusive groups |
| [blastSequenceRecogniser](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/blastSequenceRecogniser) | Classifies sequences based on a nucleotide BLAST against a set of ReferenceSequences |
| [blastSequenceRotator](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/blastSequenceRotator) | Identifies circular sequences requiring rotation using nucleotide BLAST against a set of ReferenceSequences |
| [featurePresenceRecorder](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/featurePresenceRecorder) | Generates MemberFLocNote objects based on the presence of a given Feature amongst AlignmentMembers |
| [kuiken2006CodonLabeler](http://glue-tools.cvr.gla.ac.uk/#moduleReference/moduleType/kuiken2006CodonLabeler) | Facilitates the labelling of codon positions according to a scheme suggested for HCV in Kuiken et, al. 2006 |

* * * * *