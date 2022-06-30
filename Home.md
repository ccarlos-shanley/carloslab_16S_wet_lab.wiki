Welcome to the carloslab_16S_wet_lab wiki!

Our lab typically sequences the V4 region of the 16S rRNA gene. Its short length (~250bp) allows for fully overlapping forward and reverse reads.


We use the dual index protocol as described in the paper [Development of a dual-index sequencing strategy and curation pipeline for analyzing amplicon sequence data on the MiSeq Illumina sequencing platform (Links to an external site.)](http://www.ncbi.nlm.nih.gov/pubmed/23793624) by Kozich et al.


The Illumina MiSeq Personal Sequencer can produce 2 x 250bp (or 2 x 300bp with v2 chemistry) paired-end reads and up to 8.5 Gb of data in a single run. Dual indexing of library samples allows up to 384 samples to be run simultaneously. The instrument is capable of producing in excess of 24 million reads. However, for low diversity runs about 12 million reads can be expected. A wide range of applications is possible including 16S analysis, metagenomics, genome sequencing, transcriptomics, and RNA sequencing.


There are several steps in preparing samples for sequencing on the MiSeq. Broadly, these include library generation and indexing, quality control, normalization and pooling, quantification, sequencing, run quality assessment, and data export. Keep in mind that optimization might be needed for your specific samples. An overview of each step are shown below:


16S Library prep overall workflow:

    Metagenomic DNA samples are amplified with Schloss lab dual barcode protocol. Each run should contain a negative control (Non-template PCR reactions) and ideally a positive control (mock community).
    Projects that include low input samples (samples with low DNA concentration or low ratio of DNA bacteria/host, such as antibiotic-treated animals, should undergo the nested PCR approach (or Two rounds PCR). The 1st PCR we use regular 16S primers. In the 2nd PCR, we use the PCR reaction of the 1st PCR as template for an amplification using the indexed/barcoded primers.
    Most fecal and soil DNA samples can be directly amplified with the indexed/barcoded primers (Direct PCR protocol).
    Samples undergo electrophoresis on a 1% agarose gel to ensure amplification proceeded normally.
    If there are no unspecific amplifications other than the expected band size (~452bp) and primers dimmers than proceed to library clean-up.
    If you have a lot of unspecific PCR products you might need to do a gel purification.
    Library clean up is performed using the ExoSAP-IT™ Express PCR Product Cleanup Reagent (Applied Biosystems™).
    Samples are quantified using Qubit dsDNA BR Assay Kit.
    20ng of DNA of each library (min concentration 20ng/uL) are pooled together.
    The pooled library (min concentration of 20ng/uL, but higher is better) enters the Sequencing Workflow.