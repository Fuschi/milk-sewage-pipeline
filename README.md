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
![Workflow overview](docs/pipeline_overview.svg)

## MAG reconstruction strategy

The workflow combines complementary assembly and binning strategies, informed
by two recent benchmarking studies. Han et al. (2025) motivated the use of
multi-sample binning; Kim et al. (2026) informed the choice of binners and
the evaluation of bin refinement and genome quality.

- Individual assemblies: COMEBin (single-sample), SemiBin2 and VAMB
  (multi-sample coverage within each biome).
- Biome coassemblies: COMEBin and SemiBin2.
- Refinement and quality control: DAS Tool, CheckM2 and GUNC, followed by
  dereplication with dRep.

**References**

- Han, H., Wang, Z. & Zhu, S. (2025). [Benchmarking metagenomic binning tools on real datasets across sequencing platforms and binning modes](https://doi.org/10.1038/s41467-025-57957-6). *Nature Communications*, 16, 2865.
- Kim, J. et al. (2026). [Comprehensive benchmarking of metagenomic binning tools reveals key factors for improved genome recovery](https://doi.org/10.1038/s41467-026-71521-w). *Nature Communications*, 17, 3467.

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
- `docs/`: environment setup and workflow diagram.
- `data/`: raw reads and intermediate outputs; ignored by Git.
- `results/`: exported tables, metadata and figures for downstream analyses.
  See the [data dictionary](results/README.md).
- `logs/`: execution logs; ignored by Git.
- `benchmarks/`: runtime and resource usage.
