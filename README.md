# Milk–sewage pipeline

Snakemake workflow for shotgun metagenomics of milk and sewage samples on the
OPH Slurm cluster. Bioinformatics tools run in Apptainer containers.

## Workflow

| Stage | Tools |
|---|---|
| Read cleaning and host depletion | KneadData |
| Sequence similarity | Sourmash |
| Read-based AMR and virulence profiling | KMA, ResFinder, VFDB |
| Sample assembly and biome coassembly | MEGAHIT, MetaQUAST |
| Read mapping and contig coverage | strobealign, SAMtools, CoverM |
| Genome binning | COMEBin, SemiBin2, VAMB |
| Bin refinement and quality assessment | DAS Tool, CheckM2, GUNC |
| MAG dereplication and taxonomy | dRep (95% secondary ANI), GTDB-Tk |
| MAG abundance and gene screening | CoverM, ABRicate |

Individual assemblies, multisample binning of individual assemblies, and
biome coassemblies contribute to the MAG catalogue.
See the [workflow diagram](results/pipeline_overview.svg).

## Configuration

- Reads: `data/reads_raw/{sample_id}_R1.fastq.gz` and `{sample_id}_R2.fastq.gz`.
- Sample IDs and biomes: [config/samples.tsv](config/samples.tsv).
- References, containers and versions: [config/config.yaml](config/config.yaml).
- Cluster resources and Apptainer bindings: [profiles/slurm/config.yaml](profiles/slurm/config.yaml).

Paths, Slurm accounts and resources are OPH-specific; adapt them for other
clusters. Existing OPH runs require path migration before using this layout.

## Run

Set up the [Snakemake environment](docs/conda.md), then run from the repository root:

```bash
conda activate snakemake-slurm
snakemake --profile profiles/slurm --dry-run
./submit.sh
```

The launcher submits the Snakemake controller to Slurm. Run it directly,
not with `sbatch submit.sh`.

## Structure and outputs

- `Snakefile`, `rules/`, `scripts/`: workflow and postprocessing.
- `data/`: raw reads and intermediate outputs; ignored by Git.
- `results/`: exported tables, metadata and figures for downstream analyses.
  See the [data dictionary](results/README.md).
- `logs/`: execution logs; ignored by Git.
- `benchmarks/`: runtime and resource usage.
