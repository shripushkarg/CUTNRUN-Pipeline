# CUT&RUN pipeline

A Snakemake workflow that takes paired CUT&RUN FASTQ files to annotated peaks, motifs and signal tracks.

```
FASTQ -> fastp -> bowtie2 -> filter and deduplicate -> MACS3 -> blacklist filter -> annotation, motifs
                                 -> bigWig, TSS profile, fragment sizes, FRiP, MultiQC
```

## Run it

1. Install Snakemake 8 or later: `conda create -n snakemake -c conda-forge -c bioconda "snakemake>=8" pandas`
2. List your samples in `config/samples.csv`. Put the name of the matching IgG sample in `control`, or leave it blank.
3. Check the genome, blacklist and cutoffs in `config/config.yaml`.
4. Preview, then run:

```bash
./run_pipeline.sh --cores 16 --dry-run
./run_pipeline.sh --cores 16
```

For an SGE cluster, install `snakemake-executor-plugin-cluster-generic` and use the command at the top of `run_pipeline.sh`. Tool versions are pinned in `workflow/envs/`, and Snakemake installs them on first run.

## Output

| Path | What it is |
|---|---|
| `results/peaks/{sample}.narrowPeak` | Peaks after blacklist filtering |
| `results/annotation/{sample}.txt` | Nearest gene and genomic feature for each peak (HOMER) |
| `results/motifs/{sample}/` | Known and de novo motifs. Set `motifs: false` to skip |
| `results/bigwig/{sample}.bw` | CPM-normalized signal for a genome browser |
| `results/qc/frip.tsv` | Fraction of reads in peaks |
| `results/multiqc/multiqc_report.html` | Read and alignment QC |

## Choices worth knowing

- **Use an IgG control if you have one.** Without it MACS3 estimates background from the target sample, which gives more false peaks.
- **Peaks come from real fragments** (`BAMPE`), so no fragment-size model is needed.
- **Duplicates are removed.** For very low-input CUT&RUN, where true duplicates are common, you may prefer to keep them in the target samples.

## Test it

This simulates a small genome with 38 known sites, runs everything, and checks the peaks:

```bash
python tests/make_toy_data.py toy
snakemake -s workflow/Snakefile --configfile toy/config.yaml --cores 2 --software-deployment-method conda
python tests/make_toy_data.py toy --check
```
