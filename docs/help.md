taf-bismark 3.6.0-r1 — align bisulfite reads, extract calls and view reports

Usage:
  Start in a writable project directory with your reference FASTA and reads.
  taf-bismark --help                      Show this wrapper help
  taf-bismark --version                   Show the package version
  taf-bismark -- --version                Show the upstream version
  taf-bismark bismark align --help         Show alignment options
  taf-bismark bismark2report --help        Show one command's options

Examples:
  Put the selected assembly's FASTA in reference/ before preparing it:
  taf-bismark bismark_genome_preparation --bowtie2 reference/
  taf-bismark bismark --bowtie2 --genome reference/ --basename sample reads.fq.gz
  For paired-end reads, start a fresh output directory for each run:
  taf-bismark bismark --genome reference/ -o paired -1 R1.fq.gz -2 R2.fq.gz

BAM and the text alignment report are written in the working directory or -o DIR.
Use a separate writable scratch/output directory per job. Converted reads stream
by default when supported. For temporary files instead, add --no_stream_converted;
allow enough scratch space. Select the same aligner when preparing and using an
index. To use HISAT2, for example, specify --hisat2 in both commands.
Bowtie 2 combined-index mode also streams; HISAT2 uses converted files.
For streaming scratch use container-private /tmp, not a shared mount without FIFO
support; otherwise upstream falls back to files. Paired mates must have equal counts.
--combined_genome preparation supports Bowtie 2/HISAT2, not minimap2.
CT/GA/combined preparation can run concurrently: budget memory for all indexes.
On exit 137, inspect stderr and memory limits; discard partial job outputs before
retrying in a fresh directory. A failed run's files are not complete results.

For paired-end directional TAPS input (not ordinary bisulfite reads):
  taf-bismark bismark_genome_preparation --bwamem3 reference/
  taf-bismark bismark --taps --genome reference/ -o taps -1 R1.fq.gz -2 R2.fq.gz
Keep the original FASTA and the complete Bwamem3_Index/ together. On x86-64,
bwa-mem3 needs AVX2. Preparation needs assembly-sized disk and memory.
Illumina 5-Base also requires that index: use --illumina_5base instead of --taps.
Only bwa-mem3 is supported for 5-Base. --unmapped saves unaligned pairs in these
modes; --ambiguous/--ambig_bam are not supported. SLAM-seq is not supported.

Reuse a shared reference read-only:
  The administrator prepares the complete reference as above and grants users
  read/traverse access. Set an absolute host reference path without spaces:
  BISMARK_REF=/srv/references/bismark/assembly-bowtie2
  TAFFISH_CONTAINER_BACKEND=docker TAFFISH_DOCKER_RUN_ARGS="-v ${BISMARK_REF}:/mnt:ro" taf-bismark bismark --genome /mnt reads.fq.gz
  TAFFISH_CONTAINER_BACKEND=podman TAFFISH_PODMAN_RUN_ARGS="-v ${BISMARK_REF}:/mnt:ro" taf-bismark bismark --genome /mnt reads.fq.gz
  TAFFISH_CONTAINER_BACKEND=apptainer TAFFISH_APPTAINER_RUN_ARGS="--bind ${BISMARK_REF}:/mnt:ro" taf-bismark bismark --genome /mnt reads.fq.gz

Extract and view results (single-end example above):
  taf-bismark bismark_methylation_extractor --single-end --bedGraph --comprehensive sample.bam
  taf-bismark bismark2report --alignment_report sample_SE_report.txt --output sample-report.html
  taf-bismark bismark2summary -o project-summary sample.bam
Run these in the directory with the BAM and matching report(s). Open
sample-report.html or project-summary.html in your browser; project-summary.txt
contains the tabular summary. The HTML files work offline without a server,
display forwarding or a port on Docker, Podman and Apptainer.

If no index is found, check that the original FASTA and its Bisulfite_Genome/
are together under --genome and match the chosen backend. Nothing is downloaded.
For a trusted filename containing spaces in TAFFISH 0.12, pass the inner quotes,
e.g. taf-bismark bismark --genome reference/ '"reads with spaces.fq"'.
More commands, version changes and reference provenance: see the app README.

For UMI-tagged data, exact matching remains the default:
  taf-bismark deduplicate_bismark --single --barcode sample.bam
Add --umi_mismatches N only to request tolerant UMI grouping for your assay.
If inputs would write the same output names, use separate fresh output directories.
