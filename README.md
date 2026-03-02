Here’s a clean GitHub **repository description + README intro** you can paste directly.

---

# Repository Description (short — appears under repo name)

**Automated Python workflow for analyzing 16S rRNA BLAST hit tables to identify dominant bacteria, compute read-weighted abundance, and generate taxonomic visualization and interpretation.**

---

# README.md (full description)

## 16S rRNA BLAST Hit Table Analysis Pipeline

This repository provides a simple and reproducible Jupyter Notebook workflow to interpret 16S rRNA sequencing results after BLAST analysis.
The notebook processes BLAST hit-table output and converts it into biologically meaningful information such as dominant bacterium, relative abundance, and graphical visualization.

The pipeline is designed especially for cases where a bacterial colony shows multiple sequence variants (e.g., mixed peaks in chromatogram) and the user needs to determine whether the sample is pure or mixed.

---

## What this tool does

The notebook automatically:

* Reads BLAST hit-table CSV output
* Extracts read abundance from sequence identifiers
* Selects best hit per ASV
* Calculates read-weighted taxonomic abundance
* Identifies dominant bacterium
* Generates bar plot visualization
* Produces automatic biological interpretation

---

## Input

BLAST output format:

**NCBI BLAST → Download → Hit Table (CSV)**

The query sequences should contain abundance information in the format:

```
>sequence_id;size=### 
```

---

## Output

The notebook produces:

* Dominant organism identification
* Relative abundance table
* Visualization plots
* Automatic interpretation (pure isolate vs consortium)

---

## Typical Use Case

This workflow is useful for:

* 16S rRNA bacterial identification
* Resolving mixed chromatogram peaks
* Determining colony purity
* Microbial ecology screening
* Teaching bioinformatics interpretation of sequencing data

---

## Requirements

* Python 3
* pandas
* matplotlib
* seaborn

(All dependencies install automatically inside the notebook)

---

## How to Use

1. Generate ASV sequences
2. Run BLAST (16S ribosomal RNA database)
3. Download **Hit Table (CSV)**
4. Open notebook in Google Colab
5. Upload CSV
6. Run all cells

---

## Output Interpretation

| Dominance | Interpretation                        |
| --------- | ------------------------------------- |
| >95%      | Pure bacterial isolate                |
| 70–95%    | Primary bacterium with minor variants |
| <70%      | Mixed microbial consortium            |

---

If you want, I can also write a **citation paragraph** for thesis or publication usage.
