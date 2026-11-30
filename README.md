# Comparative genomics of ascidians

## Table of contents
- [Step 1: Prepare protein sequences](#step-1-prepare-protein-sequences)
- [Step 2: Identify orthogroups and infer gene trees with OrthoFinder](#step-2-identify-orthogroups-and-infer-gene-trees-with-orthofinder)

  
## Step 1: Prepare protein sequences
The comparative analyses included seven newly assembled ascidian genomes and two public reference assemblies: _Aplidium turbinatum_ (GCF_918807975.1) and _Didemnum vexillum_ (GCA_965643705.1). We used one representative protein per gene. The starting peptide FASTAs were the final QuickProt outputs (*_repfil_pep.fasta), and the length-filtered files used for comparative analyses were named *_repfil_pep_filtered.fasta. After length filtering, the nine focal proteomes contained 226,398 protein sequences in total. Retained sequences ranged from 100 to 3,998 amino acids.

| Species | File prefix | Retained proteins | Minimum length (aa) | Maximum length (aa) |
|---|---|---:|---:|---:|
| *Aplidium coronum* | `Acoronum` | 25,973 | 100 | 3,969 |
| *Aplidium phortax* | `Aphortax` | 17,826 | 100 | 3,984 |
| *Aplidium turbinatum* | `Aturbinatum` | 30,656 | 100 | 3,977 |
| *Didemnum jucundum* | `Djucundum` | 28,501 | 100 | 3,998 |
| *Didemnum marineae* | `Dmarinae` | 30,218 | 100 | 3,945 |
| *Didemnum vexillum* | `Dvexillum` | 25,848 | 100 | 3,979 |
| *Hypsistozoa fasmeriana* | `Hfas` | 21,344 | 100 | 3,992 |
| *Hypsistozoa* sp. | `Hsp` | 18,437 | 100 | 3,980 |
| *Aplidium siderum* | `Asiderum` | 27,595 | 100 | 3,979 |
| **Total** | | **226,398** | | |

## Step 2: Identify orthogroups and infer gene trees with OrthoFinder
We ran OrthoFinder v2.5.5 on the filtered protein sequences from the nine focal ascidians and five additional species: _Ciona robusta_, _Ciona savignyi_, _Clavelina lepadiformis_, _Diplosoma virens_ and _Phallusia mammillata_. We chose these five species because annotated protein sequences were publicly available for each and their inclusion allowed us to match nodes in our species tree to those in the dated tunicate phylogeny of [Delsuc et al. (2018)](https://link.springer.com/article/10.1186/s12915-018-0499-2). OrthoFinder identified orthogroups across the 14 species, aligned protein sequences within orthogroups using MAFFT, and inferred gene trees using FastTree.
