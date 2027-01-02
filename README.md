# Bismark

Bismark aligns bisulfite sequencing reads to a reference genome and reports DNA methylation calls.

Bismark is developed by the [Bismark project](https://felixkrueger.github.io/Bismark/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `bismark` · `3.6.0-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/bismark/3.6.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/bismark) and [GHCR](https://github.com/taffish/bismark/pkgs/container/bismark).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Bismark Rust Suite 3.6.0 provides 12 main commands. The default is `bismark`. Supply your own reference FASTA. SLAM-seq is unsupported.

- `bismark_genome_preparation` prepares indexes for alignment with `bismark`. Bundled backends include Bowtie 2, HISAT2, minimap2, rammap and `bwa-mem3`. The last requires AVX2 on x86-64 and is the only backend for Illumina 5-Base.
- `deduplicate_bismark`, `bam2nuc`, `NOMe_filtering`, `filter_non_conversion` and `methylation_consistency` handle duplicate removal, filtering and quality checks.
- `bismark_methylation_extractor`, `bismark2bedGraph` and `coverage2cytosine` extract calls and convert coverage files.
- `bismark2report` and `bismark2summary` generate sample and project reports. They replace reports with matching output names.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install bismark 3.6.0-r1
```

## Data and Databases

<details>
<summary>Reference data and shared use</summary>

There is no Bismark model, standard database or automatic downloader. Supply the FASTA for the required assembly. Record its source, assembly/version, checksum, Bismark version and the index backend/options. The original FASTA **and** the entire derived `Bisulfite_Genome/` tree (or `Bwamem3_Index/` for bwa-mem3) constitute the reference. Do not reuse an index built for another backend, assembly or index layout. rammap uses the minimap2 index. Genome preparation writes next to the FASTA; budget memory and disk for the selected genome. The `--combined_index_sequential` option is for combined-index **alignment** with Bowtie 2/HISAT2, not genome preparation; see `bismark align --help`.

On a shared system, an administrator or designated owner can build and verify a new reference in its own writable directory and give users read access to files and traversal access to directories. Ordinary users can then mount that complete versioned directory **read-only**. The [help](docs/help.md) gives a copyable command for Docker, Podman and Apptainer. Select `--genome /mnt` inside the container, keep each job's inputs and writable outputs in its own working directory and do not run preparation against the read-only tree. Changing the reference means preparing a different directory, not overwriting the one in use. Reading and analysis require no network.

</details>

## Quick Start

Use the existing Bismark alignment report `sample_SE_report.txt` and keep `sample-report.html` unused to avoid replacing a report.

```sh
taf-bismark-v3.6.0-r1 bismark2report --alignment_report sample_SE_report.txt --output sample-report.html
```

Open `sample-report.html` locally. Missing optional panels do not represent zero measurements.

## Usage

### First run

Install this release from TAFFISH Hub with `taf install bismark 3.6.0-r1`. From a source checkout, use `taf install --from .` instead. `taf-bismark --version` identifies the package; `taf-bismark -- --version` identifies the Bismark executable.

Start in a fresh, writable project directory with `reads.fq.gz` and the chosen assembly's FASTA in `reference/`:

```sh
taf-bismark bismark_genome_preparation --bowtie2 reference/
taf-bismark bismark --genome reference/ --basename sample reads.fq.gz
taf-bismark bismark_methylation_extractor --single-end --bedGraph --comprehensive sample.bam
taf-bismark bismark2report --alignment_report sample_SE_report.txt --output sample-report.html
taf-bismark bismark2summary -o project-summary sample.bam
```

Open `sample-report.html` for this alignment or `project-summary.html` for the project; `project-summary.txt` is the matching table. Each page embeds its plotting code. No server, port, network or graphical environment is required on the analysis machine. Keep the BAM and conventionally named text reports together for summary discovery. If optional reports are elsewhere, pass their paths to `bismark2report`. Missing optional measurements are not zero-valued observations.

Report generation replaces existing HTML/TXT with the same output names. Use a new output name or a separate project directory to retain an earlier report; rerunning a report does not rerun the alignment. In a source checkout containing the same inputs, you can use `taf run -b docker -- bismark2report --alignment_report sample_SE_report.txt --output sample-report.html` and `taf run -b docker -- bismark2summary -o project-summary sample.bam`. The installed wrapper examples above are the normal user entry points.

The reports retain upstream layouts and statistics. With missing optional reports (or single-end input), the sample page can leave unused script placeholders for absent panels; the available panels still render. The project chart uses cumulative stack heights, so a hover value is not necessarily the individual category count, and its absolute-count plot can omit raw aligned reads when there is no deduplication report. Use the accompanying `project-summary.txt` and per-sample text reports for exact counts; do not infer zero from a missing panel or deduplicate an assay just to populate a chart. Narrow screens may require zooming or horizontal scrolling.

This package applies a [minimal report text-escaping patch](docker/report-text-escaping.patch): upstream 3.6.0 inserts sample names into JavaScript and titles/input names into HTML without escaping them. The patch makes these fields display as text, including quotes and markup, without changing counts, calculations or analysis algorithms. Only `bismark2report` and `bismark2summary` are rebuilt from the same fixed official source; `bismark report` and `bismark summary` route to those commands too. The other analysis commands retain the official binary. The raw `bismark.bin` is retained for provenance and is not the patched report entry point. Patch, Cargo lock and compiler provenance are included under `/opt/bismark/reports/provenance/`; this is still the upstream report, not a new viewer.

### Commands and aligners

| Reference or report | Docker | Podman | Apptainer |
| --- | --- | --- | --- |
| Share an existing reference | `TAFFISH_DOCKER_RUN_ARGS="-v ${BISMARK_REF}:/mnt:ro"` | `TAFFISH_PODMAN_RUN_ARGS="-v ${BISMARK_REF}:/mnt:ro"` | `TAFFISH_APPTAINER_RUN_ARGS="--bind ${BISMARK_REF}:/mnt:ro"` |
| Read sample/project HTML | Open the output file locally | Same | Same |

Set `TAFFISH_CONTAINER_BACKEND` to the matching backend; the [help](docs/help.md) shows full invocations. Use references whose terms allow the intended local or shared use; the software license does not grant rights to an assembly.

`bismark` is the default upstream executable. Use `taf-bismark -- --help` for its help, `taf-bismark bismark align --help` for alignment options, or invoke any canonical executable explicitly. Bare `taf-bismark prepare` would ask TAFFISH for an executable named `prepare`.

| Task | Canonical command(s) |
| --- | --- |
| Prepare and align | `bismark_genome_preparation`, `bismark` |
| Deduplicate and extract | `deduplicate_bismark`, `bismark_methylation_extractor` |
| Convert methylation tables | `bismark2bedGraph`, `coverage2cytosine` |
| QC and filtering | `bam2nuc`, `NOMe_filtering`, `filter_non_conversion`, `methylation_consistency` |
| Report | `bismark2report`, `bismark2summary` |

The image contains Bowtie 2 2.5.5 (default), HISAT2 2.2.2, minimap2 2.31-r1302, rammap 1.1.1 and bwa-mem3 0.18.0. bwa-mem3 requires AVX2 on x86-64; ARM64 uses the upstream NEON build. The official binary includes BINSEQ support and in-process rammap; `--rammap_subprocess` selects the separate bundled executable. Both rammap routes are experimental upstream. The default aligner output is BAM. This is not the frozen Perl suite and does not bundle Trim Galore, samtools, references or prebuilt indices.

### TAFFISH help

```sh
taf-bismark-v3.6.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/bismark/3.6.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Keep the BAM file and conventionally named text reports together so the project summary can find them. The summary includes an HTML report and a matching text table. New reports replace files with the same names.

## Technical Details

Release: [v3.6.0-r1](https://github.com/taffish/bismark/tree/v3.6.0-r1) · [Package manifest](https://github.com/taffish/bismark/blob/ebfaad29597592b3e1ff07ef01a9bb41881c7fa8/taffish.toml) · Image: `ghcr.io/taffish/bismark:3.6.0-r1`

<details>
<summary>Package overview</summary>

`taf-bismark` runs the [Bismark Rust Suite](https://github.com/FelixKrueger/Bismark/releases/tag/bismark-rust-v3.6.0) for bisulfite read alignment, methylation extraction, QC and offline reporting. The TAFFISH tool version is **3.6.0-r1**; the image is `ghcr.io/taffish/bismark:3.6.0-r1` (native Linux amd64 and arm64). For runnable examples, see [command help](docs/help.md) or `taf-bismark --help`.

</details>

<details>
<summary>What changed in 3.6.0</summary>

- Bowtie 2 combined-index alignment now streams converted reads in directional, PBAT and all three non-directional models. With named pipes available, no converted-read FASTQ files are written in `--temp_dir`. `--no_stream_converted` retains file conversion; HISAT2 still uses files.
- Paired `--combined_index_single_pass` now rejects mates with unequal record counts instead of silently stopping at the shorter input, and propagates a killed Bowtie 2 process as exit `128 + N`.
- On filesystems without named-pipe support, such as some macOS Podman shared mounts, the upstream command falls back to file conversion. Use container-private `/tmp` for streaming scratch, or budget disk space for the explicit file mode. Do not assume a shared host directory supports FIFOs.

The 3.5.1 behavior remains:

- When an aligner or indexer is killed by signal N, alignment/preparation now exits with `128 + N` (for example, `137` for SIGKILL) instead of a generic failure. Other errors still return `1`. Inspect stderr and do not use partial outputs from a failed run; a signal alone does not prove that memory exhaustion was the cause.
- With `--no_stream_converted`, an interrupted/failed aligner may leave a converted FASTQ in the job's scratch directory as well as incomplete analysis outputs. The upstream commands do not promise transactional rollback. Retain diagnostics, use a fresh job/scratch directory for retry, and remove only identified files from the failed job when they are no longer needed; never clean a shared reference or another job's directory.
- `--combined_genome` preparation now runs the CT, GA and combined index builds concurrently, with the same index contents but potentially higher peak memory. Plan sufficient memory; `--combined_index_sequential` controls alignment and does not serialize this three-index preparation path.
- Preparation rejects `--minimap2 --combined_genome` before writing output. Combined mode supports Bowtie 2/HISAT2: prepare with `--combined_genome`, then align with `--combined_index`. For minimap2, keep the ordinary separate CT/GA indexes and omit both combined flags.

The 3.5.0 changes remain:

- `--illumina_5base` now uses bwa-mem3 only. Prepare with `bismark_genome_preparation --bwamem3`; older 5-Base commands selecting minimap2, Bowtie 2, HISAT2 or rammap, or their tuning/path options, are rejected. Ordinary bisulfite alignment retains the other aligners.
- `--unmapped` now writes unaligned pairs for 5-Base and TAPS. `--ambiguous` and `--ambig_bam` are rejected in these modes; all three options are rejected with the consensus-from-BAM and bisulfite-BAM conversion modes.
- `bismark_genome_preparation --slam` is removed and fails explicitly. Alignment already rejected SLAM-seq in Rust 3.x; this image is not a SLAM-seq workflow.
- Existing streaming/file conversion, collision protection and opt-in UMI tolerance remain. `deduplicate_bismark --umi_mismatches N` requires regular-file inputs and `--barcode`/`--umi` or `--bclconvert`; the default `0` retains exact matching.

The existing TAPS/Illumina 5-Base bwa-mem3, CRAM and rammap paths remain. For directional TAPS, prepare with `taf-bismark bismark_genome_preparation --bwamem3 reference/`, then use `taf-bismark bismark --taps --genome reference/ -1 R1.fq.gz -2 R2.fq.gz`. TAPS does not separate 5mC from 5hmC or call variants. For mapped CRAM, pass the exact reference with the relevant command's `--cram_ref`. Consult the [version-matched notes](https://github.com/FelixKrueger/Bismark/blob/5e831234894684bb9361a73040e5ff3101059146/docs/src/content/docs/rust/illumina-5-base.md) before comparing releases. Packaging tests are not scientific validation.

bwa-mem3 indices are assembly-specific and can be large: upstream estimates roughly 104 GB RAM to build a human index and 23 GB for the index; temporary build files require additional disk space. Very small paired-end inputs may not supply enough unique pairs for bwa-mem3's insert-size estimation, yielding no accepted paired alignments; inspect the alignment report and stderr, not just the presence of a BAM. Only tiny artificial references are used in packaging tests. Neither a genome nor a prepared index is downloaded or bundled.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-only.

### Build, licenses and citation

The native images measure 453,697,325 bytes (432.7 MiB) on amd64 and 462,760,626 bytes (441.3 MiB) on arm64, as reported by the local Docker engines; registry download sizes differ. The bwa-mem3 runtime includes Debian's OpenMP library and its LLVM dependency; compilers and build caches are not included. Reference FASTA, indices and analysis results require additional disk space.

Native builds and generated-wrapper checks passed on ARM64 Docker/Podman and amd64 Docker/Podman/Apptainer. Checks include offline analysis, ordinary-user/read-only execution, shared references, incomplete-index recovery, repeated use, combined streaming, unequal mates and signal handling. The two report commands were checked against the official executable for normal-output byte equality, literal-name handling and unchanged statistics. Packaging tests use tiny synthetic/public fixtures, not production scientific data, and do not establish scientific accuracy for a particular assay.

The official Linux suite assets and source at commit `5e831234894684bb9361a73040e5ff3101059146` are SHA-256 checked. The canonical version shim exposes the pipeline-compatible banner and routes the two report subcommands to their text-escaped builds; analysis calls go to the official executable. Aligner sources are pinned; the retained HISAT2 SIMDe portability patch allows native ARM64 compilation. Base images have fixed digests, and the report build uses the upstream Cargo lock. Distribution package repositories and Cargo registry/git availability can change, so a clean rebuild also depends on those external inputs.

TAFFISH packaging is Apache-2.0; Bismark is GPL-3.0-only. Bowtie 2 and HISAT2 retain their GPL licenses; minimap2, rammap and bwa-mem3 are MIT. Bundled sources, checksums and third-party notices are under `/opt/bismark/share`, `/opt/aligners/share`, `/opt/rammap/share` and `/opt/bwamem3/share`. See the [upstream manual](https://felixkrueger.github.io/Bismark/) and cite [Krueger and Andrews, Bioinformatics (2011)](https://doi.org/10.1093/bioinformatics/btr167).

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
