# Awesome Digital Biology [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg) ![Stars](https://img.shields.io/github/stars/rajeshgangireddy/awesome-digital-biology?style=social) ![Last Commit](https://img.shields.io/github/last-commit/rajeshgangireddy/awesome-digital-biology)

> A curated, **actively-maintained** list of deep learning research, models,
> tools, and datasets for **digital biology** — protein structure prediction,
> protein/binder/antibody design, molecular generation, genomics & single-cell
> foundation models, and the software that powers them.

Why this list exists: the AI-for-biology space is exploding, but resources are
scattered across dozens of narrow, often-stale lists. This repo aims to be the
**single go-to hub** — broad in scope, strict in curation, and kept fresh via
an automated scanning bot that creates a PR for new papers every 2 days (see
[Recent Papers](docs/staging/recent-papers.md), triaged into the sections
below by maintainers/contributors).

Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Table of Contents

- [Protein Structure Prediction](#protein-structure-prediction)
- [Protein & Binder/Antibody Design](#protein--binderantibody-design)
- [Molecular Generation & Drug Discovery](#molecular-generation--drug-discovery)
- [Genomics / DNA & RNA Foundation Models](#genomics--dna--rna-foundation-models)
- [Single-Cell & Omics Foundation Models](#single-cell--omics-foundation-models)
- [Multi-modal / Foundation Models for Biology](#multi-modal--foundation-models-for-biology)
- [Skills and Agents](#skills-and-agents)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Tools, Libraries & Servers](#tools-libraries--servers)
  - [Protein Structure Visualization](#protein-structure-visualization)
- [Platforms & Model Hubs](#platforms--model-hubs)
- [Labs, Companies & Communities](#labs-companies--communities)
- [Recent Papers (unreviewed, bot-updated)](docs/staging/recent-papers.md)
- [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#contributing)

## Entry format

Each entry uses the canonical project or work name first, followed by a short
descriptor when it adds context. Links are project-specific: include the
primary link and only useful complementary links such as a paper, code,
dataset, project page, demo, or benchmark.

```markdown
| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **Project name** — Short descriptor | [paper](...) · [code](...) ![Stars](...) | 2025 | Authors · Organization | Keywords or summary |
```

Papers and releases are listed **newest first** within each section. A
![Highlight](https://img.shields.io/badge/-Highlight-orange) badge at the
beginning of the Project / work cell marks an especially significant
landmark, field-defining work, or must-read resource. A dynamic
![Stars](https://img.shields.io/github/stars/owner/repo?style=social) badge
belongs next to the relevant primary GitHub link and is included only when a
public repository exists. Badges are editorial and popularity signals, not
quality guarantees.

## Protein Structure Prediction

<details open>
<summary>Projects and papers</summary>

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **TriHyena** — Subcubic triangle mixer for protein structure models | [paper](https://arxiv.org/abs/2611.35055) · [code](https://github.com/NVIDIA-BioNeMo/nvSubquadratic) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/nvSubquadratic?style=social) | 2026 | Moradzadeh et al. | arXiv preprint; reusable pair-representation mixer for structure-model trunks, not a standalone predictor; the implementation notes that its explicit-convolution path remains cubic |
| **BioEmu2** — Foundation model for biomolecular structure and dynamics | [code](https://github.com/microsoft/bioemu2) ![Stars](https://img.shields.io/github/stars/microsoft/bioemu2?style=social) | 2026 | Microsoft Research AI for Science | Predicts folded structures, samples equilibrium conformational ensembles, and propagates structures forward in time |
| **ESMFold2** — Single-sequence all-atom protein structure prediction | [paper](https://www.biorxiv.org/content/10.64898/2026.06.03.729735) · [code](https://github.com/Biohub/esm) ![Stars](https://img.shields.io/github/stars/Biohub/esm?style=social) · [model](https://huggingface.co/biohub/ESMFold2) | 2026 | Biohub | ESMC-based diffusion predictor for fast single-sequence all-atom structure prediction; MIT release with Biohub acceptable-use terms |
| **Protenix** — Open AlphaFold 3 reproduction | [paper](https://www.biorxiv.org/content/10.64898/2026.02.05.703733) · [code](https://github.com/bytedance/Protenix) ![Stars](https://img.shields.io/github/stars/bytedance/Protenix?style=social) | 2026 | ByteDance | Open protein, nucleic-acid, ligand, and RNA-MSA structure-prediction pipeline; Protenix-v1 code and weights are Apache-2.0, while v2 weights are proprietary |
| **OpenFold-3** — Open-source AlphaFold3-style biomolecular structure prediction model | [project](https://github.com/aqlaboratory/openfold-3) ![Stars](https://img.shields.io/github/stars/aqlaboratory/openfold-3?style=social) · [release](https://github.com/OpenBind-Consortium/OpenBind-0-model-release-info) · [benchmark](https://github.com/OpenBind-Consortium/EV-A71_2A_benchmark) · [data](https://zenodo.org/records/22037460) | 2026 | AlQuraishi Lab · OpenFold Consortium | Open AlphaFold3-style model with open training code; OpenBind-0 is the default model (as of September 2026); [announcement](https://openbind.uk/news/blog-openbind-0-advancing-open-molecular-structure-prediction/); Apache 2.0; 717 discovery-relevant ligand-bound structures |
| **AtlasFold** — Protein folding with metagenomic-scale language models | [paper](https://www.biorxiv.org/content/10.64898/2026.09.04.749352v2) · [code](https://github.com/SeonghwanSeo/atlasfold) ![Stars](https://img.shields.io/github/stars/SeonghwanSeo/atlasfold?style=social) | 2026 | Seo et al. · KAIST / K-Fold initiative | MIT-licensed, trainable protein-language-model family for MSA-free monomer folding and protein-complex prediction, with released checkpoints, data, and benchmark artifacts |
| **SimpleFold** — Folding Proteins is Simpler than You Think | [paper](https://arxiv.org/abs/2509.18480) · [code](https://github.com/apple/ml-simplefold) ![Stars](https://img.shields.io/github/stars/apple/ml-simplefold?style=social) | 2025 | Wang et al. · Apple | Flow matching, transformer-only, no triangle attention |
| **Chai-1** — Multimodal biomolecular interaction prediction | [paper](https://www.biorxiv.org/content/10.1101/2024.10.10.615955) · [code](https://github.com/chaidiscovery/chai-lab) ![Stars](https://img.shields.io/github/stars/chaidiscovery/chai-lab?style=social) | 2024 | Chai Discovery | Open multimodal structure prediction for proteins, nucleic acids, ligands, glycans, covalent bonds, templates, and restraints; Apache-2.0 |
| **RoseTTAFold All-Atom** — Generalized all-atom biomolecular modeling | [paper](https://doi.org/10.1126/science.adl2528) · [code](https://github.com/baker-laboratory/RoseTTAFold-All-Atom) ![Stars](https://img.shields.io/github/stars/baker-laboratory/RoseTTAFold-All-Atom?style=social) | 2024 | Krishna et al. · Baker Lab | Science; predicts protein, nucleic-acid, ligand, metal, and covalent-modification complexes; repository and dependency licensing must be checked separately |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **AlphaFold 3** — Accurate structure prediction of biomolecular interactions | [paper](https://www.nature.com/articles/s41586-024-07487-w) · [code](https://github.com/google-deepmind/alphafold3) ![Stars](https://img.shields.io/github/stars/google-deepmind/alphafold3?style=social) | 2024 | Abramson et al. · Google DeepMind & Isomorphic Labs | Nature; diffusion, biomolecular complexes |
| **OpenFold** — Retraining AlphaFold2 yields new insights into its learning mechanisms | [paper](https://www.nature.com/articles/s41592-024-02272-z) · [code](https://github.com/aqlaboratory/openfold) ![Stars](https://img.shields.io/github/stars/aqlaboratory/openfold?style=social) | 2024 | Ahdritz et al. · Columbia University | Nature Methods; open reimplementation, trainable |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **ColabFold** — Making protein folding accessible to all | [paper](https://www.nature.com/articles/s41592-022-01488-1) · [code](https://github.com/sokrypton/ColabFold) ![Stars](https://img.shields.io/github/stars/sokrypton/ColabFold?style=social) | 2022 | Mirdita et al. · Seoul National University & Harvard Medical School | Nature Methods; accessible inference, MSA search, notebooks |
| **ESMFold** — Language models of protein sequences at the scale of evolution enable accurate structure prediction | [paper](https://www.biorxiv.org/content/10.1101/2022.07.20.500902) · [code](https://github.com/facebookresearch/esm) ![Stars](https://img.shields.io/github/stars/facebookresearch/esm?style=social) | 2022 | Lin et al. · Meta AI (FAIR) | Protein language model, single-sequence folding |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **AlphaFold** — Highly accurate protein structure prediction | [paper](https://www.nature.com/articles/s41586-021-03819-2) · [code](https://github.com/google-deepmind/alphafold) ![Stars](https://img.shields.io/github/stars/google-deepmind/alphafold?style=social) | 2021 | Jumper et al. · Google DeepMind | Nature; structure prediction, Evoformer, MSA |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **RoseTTAFold** — Accurate prediction of protein structures and interactions using a three-track network | [paper](https://www.science.org/doi/10.1126/science.abj8754) · [code](https://github.com/RosettaCommons/RoseTTAFold) ![Stars](https://img.shields.io/github/stars/RosettaCommons/RoseTTAFold?style=social) | 2021 | Baek et al. · University of Washington (Baker Lab) | Science; three-track network, structure prediction |

</details>

## Protein & Binder/Antibody Design

<details open>
<summary>Projects and papers</summary>

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **AlphaProtein Novo** — Motif- and ligand-conditioned enzyme design | [paper](https://www.biorxiv.org/content/10.64898/2026.10.01.756017v1) · [code](https://github.com/google-deepmind/alphaprotein-novo) ![Stars](https://img.shields.io/github/stars/google-deepmind/alphaprotein-novo?style=social) | 2026 | Wu et al. · Google DeepMind & Caltech collaborators | bioRxiv preprint; diffusion pipeline jointly generates protein structures and sequences conditioned on catalytic motifs and ligand context. Code is Apache-2.0; generator weights and outputs are restricted to specified non-commercial uses |
| **RFDpoly** — De novo design of RNA and nucleoprotein complexes | [paper](https://doi.org/10.1038/s41592-026-03340-2) · [code](https://github.com/RosettaCommons/RFDpoly) ![Stars](https://img.shields.io/github/stars/RosettaCommons/RFDpoly?style=social) | 2026 | Favor et al. · University of Washington (Baker Lab) | Nature Methods; diffusion-based design of RNA and protein-nucleic acid assemblies; the repository links tutorials and model checkpoints |
| **Artios** — Ligand-aware protein motif scaffolding and sequence design | [code](https://github.com/Ligo-Biosciences/artios) ![Stars](https://img.shields.io/github/stars/Ligo-Biosciences/artios?style=social) · [release](https://github.com/Ligo-Biosciences/artios/releases/tag/v0.1.1) · [backbone model](https://huggingface.co/Ligo-Biosciences/ArtiosBackbone) · [sequence model](https://huggingface.co/Ligo-Biosciences/ArtiosPotts) | 2026 | Ligo Biosciences | Software/model release; ArtiosBackbone scaffolds catalytic or binding motifs with ligands, while ArtiosPotts designs sequences in ligand context; designs require computational and experimental validation |
| **RFD4-Proteina** — Joint protein sequence and all-atom structure generation | [code](https://github.com/RosettaCommons/RFD4-Proteina) ![Stars](https://img.shields.io/github/stars/RosettaCommons/RFD4-Proteina?style=social) · [model](https://huggingface.co/nvidia/RFD4-Proteina) · [project](https://rfd4-proteina.org/) | 2026 | Corley et al. · University of Washington (Baker Lab) & NVIDIA GenAIR | Generates protein sequences and all-atom structures together, conditioned on molecular context such as targets, motifs, ligands, or selected structural features |
| **ProteoCraft** — Protein binder design as proposal-verification search | [paper](https://arxiv.org/abs/2611.03963) · [code](https://github.com/smiles724/ProteoCraft_v1) ![Stars](https://img.shields.io/github/stars/smiles724/ProteoCraft_v1?style=social) | 2026 | Wu et al. · Stanford University & HKUST (Guangzhou) | arXiv preprint; combines gradient-guided sequence proposals with two-stage Monte Carlo tree search and ESMFold2-based structural checks; experimental results are author-reported |
| **BindCraft2 (BC2)** — Multi-modal protein binder design suite | [code](https://github.com/PacesaLab/BindCraft2) ![Stars](https://img.shields.io/github/stars/PacesaLab/BindCraft2?style=social) · [release](https://github.com/PacesaLab/BindCraft2/releases/tag/v1.0.1) | 2026 | PacesaLab | Software release; AlphaFold2/ProteinMPNN optimization and structural filtering for de novo, scaffolded, cyclic-peptide, and multistate binder design |
| **Membrane Protein Expression Prediction** — Sequence-to-expression prediction for a model membrane protein | [paper](https://doi.org/10.1021/acssynbio.6c00206) · [code](https://github.com/Curnow-Lab-University-of-Bristol/Membrane-protein-library-ML) ![Stars](https://img.shields.io/github/stars/Curnow-Lab-University-of-Bristol/Membrane-protein-library-ML?style=social) · [data](https://github.com/Curnow-Lab-University-of-Bristol/Membrane-protein-library-ML/blob/main/labelled_fasta.csv) | 2026 | Shen et al. · University of Edinburgh & University of Bristol | ACS Synthetic Biology; FACS-validated expression-prediction dataset for a model membrane protein |
| **MULTI-evolve** — Model-guided engineering of multi-mutant proteins | [paper](https://doi.org/10.1126/science.aea1820) · [code](https://github.com/ArcInstitute/MULTI-evolve) ![Stars](https://img.shields.io/github/stars/ArcInstitute/MULTI-evolve?style=social) | 2026 | Tran et al. · Arc Institute & Patrick Hsu Lab | End-to-end workflow using protein language models, epistatic modeling, and MULTI-assembly for targeted multi-mutant design; Science |
| **Proteina-Complexa** — Atomistic protein binder design with generative pretraining and test-time search | [paper](https://openreview.net/forum?id=qmCpJtFZra) · [code](https://github.com/NVIDIA-BioNeMo/Proteina-Complexa) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/Proteina-Complexa?style=social) · [project](https://research.nvidia.com/labs/genair/proteina-complexa/) | 2026 | Didi et al. · NVIDIA BioNeMo & collaborators | Flow-based generation jointly models binder backbones, side chains, and sequences, with search-based optimization and experimental validation; ICLR 2026 oral paper |
| **DISCO** — Diffusion for sequence-structure co-design | [paper](https://arxiv.org/abs/2604.05181) · [code](https://github.com/DISCO-design/DISCO) ![Stars](https://img.shields.io/github/stars/DISCO-design/DISCO?style=social) · [model](https://huggingface.co/DISCO-Design/DISCO) | 2026 | Rector-Brooks et al. · DISCO Design collaborators | Multimodal generation jointly co-designs protein sequence and structure around ligands, DNA, or RNA; arXiv preprint |
| **BoltzGen** — Generative modeling for biomolecular design | [project](https://github.com/HannesStark/boltzgen) ![Stars](https://img.shields.io/github/stars/HannesStark/boltzgen?style=social) | 2025 | Stärk et al. · MIT | Generative model, binder/complex design |
| **Chai-2** — Experimental antibody design model | [project](https://www.chaidiscovery.com/news/chai-2-mab) | 2025 | Chai Discovery | Chai Discovery reports experimentally validated design of full-length, drug-like monoclonal antibodies; no public implementation or weights are linked |
| **PXDesign** — Protein binder design with geometric deep learning | [code](https://github.com/bytedance/PXDesign) ![Stars](https://img.shields.io/github/stars/bytedance/PXDesign?style=social) | 2025 | Luo et al. · University of Washington & collaborators | Open binder-design pipeline combining target-conditioned generation and sequence design; Apache-2.0 repository with separately licensed model/tool dependencies |
| **Boltz-1** — Democratizing biomolecular interaction modeling | [code](https://github.com/jwohlwend/boltz/tree/v1.0.0) ![Stars](https://img.shields.io/github/stars/jwohlwend/boltz?style=social) | 2024 | Wohlwend et al. · MIT (Jameel Clinic) | Open-source AlphaFold3-class model |
| **AntiFold** — Sequence design for antibody variable regions | [code](https://github.com/oxpig/AntiFold) ![Stars](https://img.shields.io/github/stars/oxpig/AntiFold?style=social) | 2023 | Hummer et al. · Oxford Protein Informatics Group | Antibody-focused protein language model for designing variable-region sequences while preserving structural and functional constraints |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **RFdiffusion** — De novo design of protein structure and function | [paper](https://www.nature.com/articles/s41586-023-06415-8) · [code](https://github.com/RosettaCommons/RFdiffusion) ![Stars](https://img.shields.io/github/stars/RosettaCommons/RFdiffusion?style=social) | 2023 | Watson et al. · University of Washington (Baker Lab) | Nature; diffusion, binders, scaffolding; [preprint](https://www.biorxiv.org/content/10.1101/2022.12.09.519842) |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **ProteinMPNN** — Robust deep learning-based protein sequence design | [paper](https://www.science.org/doi/10.1126/science.add2187) · [code](https://github.com/dauparas/ProteinMPNN) ![Stars](https://img.shields.io/github/stars/dauparas/ProteinMPNN?style=social) | 2022 | Dauparas et al. · University of Washington (Baker Lab) | Science; fixed-backbone sequence design |
| **De novo binders** — Design of protein-binding proteins from the target structure alone | [paper](https://www.nature.com/articles/s41586-022-04654-9) | 2022 | Cao et al. · University of Washington (Baker Lab) | Nature; target-only binder design |
| **Conditional Antibody Design** — 3D equivariant graph translation | [paper](https://arxiv.org/abs/2208.06073) | 2022 | Kong et al. · Tsinghua University | NeurIPS; antibody design, CDR generation |
| **Protein language model hallucination** — Language models generalize beyond natural proteins | [paper](https://www.biorxiv.org/content/10.1101/2022.12.21.521521) | 2022 | Verkuil et al. · Meta AI (FAIR) | bioRxiv; ESMFold, hallucination, fixed-backbone design |

</details>

## Molecular Generation & Drug Discovery

<details open>
<summary>Projects and papers</summary>

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **Zatom-2** — Multitask atomistic generative modeling across domains | [paper](https://arxiv.org/abs/2610.11454) · [code](https://github.com/Zatom-AI/nucleus) ![Stars](https://img.shields.io/github/stars/Zatom-AI/nucleus?style=social) · [model](https://huggingface.co/Zatom-AI/Zatom-2) | 2026 | Cretu et al. | arXiv preprint; atomistic model pretrained on molecule and material structures, with a low-data protein-generation transfer experiment; code and checkpoints released |
| **PackFlow** — Generative molecular crystal structure prediction | [paper](https://arxiv.org/abs/2602.20140) · [code](https://github.com/learningmatter-mit/packflow) ![Stars](https://img.shields.io/github/stars/learningmatter-mit/packflow?style=social) | 2026 | Subramanian et al. · MIT & affiliated collaborators | arXiv; flow matching with reinforcement-learning alignment for crystal packing |
| **Contrastive KERMT** — Molecular graph foundation model for ADMET prediction | [paper](https://arxiv.org/abs/2606.11508) · [code](https://github.com/NVIDIA-BioNeMo/KERMT) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/KERMT?style=social) · [model](https://huggingface.co/nvidia/NV-KERMT-70M-v2) | 2026 | Xue et al. · NVIDIA BioNeMo | Contrastive graph-transformer pretraining for downstream multi-task ADMET property prediction; model v2 release |
| **GenMol** — Drug-discovery generalist with discrete diffusion | [paper](https://arxiv.org/abs/2501.06158) · [code](https://github.com/NVIDIA-BioNeMo/genmol) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/genmol?style=social) · [model](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/clara/resources/genmol_v2) | 2025 | Lee et al. · NVIDIA | Masked discrete diffusion over SAFE molecular sequences with fragment remasking and molecular-context guidance; ICML |
| **Boltz-2** — Biomolecular structure and binding-affinity prediction | [paper](https://www.biorxiv.org/content/10.1101/2025.06.14.659707) · [code](https://github.com/jwohlwend/boltz/tree/v2.0.0) ![Stars](https://img.shields.io/github/stars/jwohlwend/boltz?style=social) | 2025 | Wohlwend et al. · MIT & collaborators | Boltz-1 successor jointly predicting complex structures and ligand-binding affinity; MIT code and weights, with training/evaluation release still evolving |
| **DiffDock-L** — Diffusion-based molecular docking | [paper](https://arxiv.org/abs/2402.18396) · [code](https://github.com/gcorso/DiffDock) ![Stars](https://img.shields.io/github/stars/gcorso/DiffDock?style=social) | 2024 | Corso et al. · MIT & collaborators | Updated DiffDock model with improved performance and generalization for protein–ligand pose generation; use the official repository for released checkpoints and inference |
| **PocketFlow** — Protein pocket generation with prior-informed flow matching | [paper](https://arxiv.org/abs/2409.19520) · [code](https://github.com/zaixizhang/PocketFlow) ![Stars](https://img.shields.io/github/stars/zaixizhang/PocketFlow?style=social) | 2024 | Zhang et al. · Tsinghua University & collaborators | NeurIPS; generates protein pockets with prior-informed flow matching for structure-based molecular design |
| **MolCRAFT** — Structure-based 3D molecular generation | [paper](https://arxiv.org/abs/2404.12141) · [code](https://github.com/GenSI-THUAIR/MolCRAFT) ![Stars](https://img.shields.io/github/stars/GenSI-THUAIR/MolCRAFT?style=social) | 2024 | GenSI-THUAIR | 3D molecular generation conditioned on protein pockets; released implementation and checkpoints; check repository terms before commercial use |
| **Uni-Mol2** — Universal 3D molecular representation learning | [paper](https://arxiv.org/abs/2405.11769) · [code](https://github.com/deepmodeling/Uni-Mol) ![Stars](https://img.shields.io/github/stars/deepmodeling/Uni-Mol?style=social) | 2024 | Zhou et al. · DP Technology | Scalable 3D molecular foundation model for property prediction, conformation, and structure-based drug-discovery tasks |
| **Molecule generation with structural motifs** — Molecule Generation For Target Protein Binding with Structural Motifs | [paper](https://openreview.net/forum?id=Rq13idF0F73) | 2023 | Zhang et al. · Shanghai Jiao Tong University | ICLR; structure-based drug design, fragment generation |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **EDM** — Equivariant diffusion for molecule generation in 3D | [paper](https://arxiv.org/abs/2203.17003) · [code](https://github.com/ehoogeboom/e3_diffusion_for_molecules) ![Stars](https://img.shields.io/github/stars/ehoogeboom/e3_diffusion_for_molecules?style=social) | 2022 | Hoogeboom et al. · University of Amsterdam | ICML; 3D diffusion, equivariance |
| **Antimicrobial peptide generation** — Accelerated antimicrobial discovery via deep generative models and molecular dynamics simulations | [paper](https://www.nature.com/articles/s41551-021-00689-x) | 2021 | Das et al. · IBM Research | Nature Biomedical Engineering; generative autoencoder, antimicrobial peptides |

</details>

## Genomics / DNA & RNA Foundation Models

<details open>
<summary>Projects and papers</summary>

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **CodonFM** — Codon-level RNA foundation models and 5B checkpoints | [paper](https://research.nvidia.com/labs/dbr/assets/data/manuscripts/nv-codonfm-preprint.pdf) · [code](https://github.com/NVIDIA-BioNeMo/CodonFM) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/CodonFM?style=social) · [models](https://huggingface.co/collections/nvidia/codonfm) | 2026 | Darabi et al. · NVIDIA & collaborators | NVIDIA's Dec 2026 5B and 5B-CDWT checkpoints extend the existing 80M–1B model family; codon-level masked models support coding-sequence representation and variant analysis |
| **MXfold2** — RNA secondary-structure learning with chemical-probing data | [paper](https://www.biorxiv.org/content/10.64898/2026.11.18.767577v1) · [code](https://github.com/mxfold/mxfold2) ![Stars](https://img.shields.io/github/stars/mxfold/mxfold2?style=social) · [reproducibility](https://github.com/mxfold/mxfold2-data) | 2026 | Yamauchi et al. · Institute of Science Tokyo | bioRxiv preprint; uses chemical-probing profiles to train sequence-only RNA secondary-structure prediction; companion repository provides source data and reproduction recipes |
| **RiboLoop** — Parameter-efficient, recurrent RNA foundation models | [paper](https://arxiv.org/abs/2612.12434) · [code](https://github.com/mbzuai-pai/RiboLoop) ![Stars](https://img.shields.io/github/stars/mbzuai-pai/RiboLoop?style=social) · [models](https://huggingface.co/collections/mbzuai-pai-lab/riboloop-foundation-models-6b0728d48b18b4207d600c42) | 2026 | Zhang et al. · MBZUAI PAI Lab | arXiv preprint; reuses Transformer weights across recurrent steps; code is PolyForm Noncommercial and model weights are CC BY-NC |
| **ModFormer** — Structure-aware model of transcriptome-wide A-to-I RNA editing | [paper](https://doi.org/10.64898/2026.11.23.768611) · [code](https://github.com/nygctech/ModFormer) ![Stars](https://img.shields.io/github/stars/nygctech/ModFormer?style=social) · [weights](https://zenodo.org/records/24300574) | 2026 | Slater et al. | bioRxiv preprint; integrates RNA sequence and predicted structure to predict A-to-I editing sites and rates; code and checkpoints are public, while the frozen RiNALMo backbone must be obtained separately |
| **LocoGen** — Locality-controlled guidance for regulatory DNA design | [paper](https://arxiv.org/abs/2610.41736) · [code](https://github.com/Lotfollahi-lab/LocoGen) ![Stars](https://img.shields.io/github/stars/Lotfollahi-lab/LocoGen?style=social) · [checkpoints](https://huggingface.co/DabinJeong/LocoGen) | 2026 | Jeong et al. · Wellcome Sanger Institute | arXiv preprint; applies guidance locally to preserve invariant regulatory positions; the backbone and reward oracles are separate dependencies |
| **COMPASS** — Evo-PIN-powered database of prokaryotic noncoding sequences | [paper](https://www.biorxiv.org/content/10.64898/2026.10.21.760802v1) · [database](https://compass.arcinstitute.org/) | 2026 | Sun et al. · Arc Institute & collaborators | bioRxiv preprint; organizes 376M intergenic regions into 5.14M clusters for exploration and agent-assisted discovery; candidate functions are computationally nominated |
| **Bolero** — Cell-state-conditioned DNA-to-function model | [paper](https://www.biorxiv.org/content/10.64898/2026.10.19.760026v1) · [code](https://github.com/liuhlab/bolero) ![Stars](https://img.shields.io/github/stars/liuhlab/bolero?style=social) · [data](https://huggingface.co/datasets/arcinstitute/bolero-data) | 2026 | Liu et al. · Arc Institute & collaborators | bioRxiv preprint; released code, checkpoints, and data; paper reports 10.7M cells/33 datasets, while the repository reports 10.8M/36 |
| **Carbon-A-1.2B** — Eukaryotic coding-sequence annotation at single-base resolution | [model](https://huggingface.co/HuggingFaceBio/Carbon-A-1.2B) | 2026 | HuggingFaceBio | MIT-licensed, 1.2B-parameter model for strand-specific CDS occupancy in eukaryotic genomes (up to 98,304 bp); the supplied evaluation panel was used in training, and inference checks do not establish independent accuracy |
| **GPN-Star** — Phylogeny-aware genomic language model | [paper](https://doi.org/10.1038/s41586-026-11005-5) · [code](https://github.com/songlab-cal/gpn) ![Stars](https://img.shields.io/github/stars/songlab-cal/gpn?style=social) · [model](https://huggingface.co/collections/songlab/gpn-star-68c0c055acc2ee51d5c4f129) | 2026 | Ye et al. · Song Lab | Nature; uses whole-genome alignments and species-tree representations for genomic modeling; public checkpoints and model-organism resources are available |
| **Shorkie PyTorch port** — Unofficial PyTorch reproduction of a fungal DNA language model | [paper](https://doi.org/10.1101/2025.09.19.677475) · [code](https://github.com/ZiyanZhuang/shorkie-pytorch) ![Stars](https://img.shields.io/github/stars/ZiyanZhuang/shorkie-pytorch?style=social) · [weights](https://huggingface.co/ZiyanZhuang/shorkie-lm-165-method-rebuild-v1.1) | 2026 | Zhuang · Tianjin University; Shenzhen Loop Area Institute | Unofficial community implementation of Calico's 16 kb Shorkie model; released weights use a reconstructed 165-genome corpus, not the original supervised model or training corpus |
| **RNAPro** — RNA 3D structure prediction with templates and RNA foundation-model features | [paper](https://www.biorxiv.org/content/10.64898/2025.12.30.696949v1) · [code](https://github.com/NVIDIA-BioNeMo/RNAPro) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/RNAPro?style=social) · [model](https://huggingface.co/nvidia/RNAPro-Public-Best-500M) | 2026 | Lee et al. · NVIDIA BioNeMo & collaborators | RNA structure prediction combining templates, MSAs, RibonanzaNet2, and Protenix; bioRxiv preprint and released checkpoints |
| **JEPA-DNA** — Joint-embedding predictive genomic foundation model | [paper](https://arxiv.org/abs/2602.17162) · [code](https://github.com/NVIDIA-BioNeMo/JEPA-DNA) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/JEPA-DNA?style=social) · [model](https://huggingface.co/collections/nvidia/jepa-dna) | 2026 | Larey et al. · NVIDIA & collaborators | Combines generative pretraining with a joint-embedding predictive objective for DNA representation learning; arXiv preprint |
| **RIBOSPAN** — Long-context RNA foundation model | [paper](https://arxiv.org/abs/2608.22849) · [code](https://github.com/GAIR-NLP/RIBOSPAN-FM) ![Stars](https://img.shields.io/github/stars/GAIR-NLP/RIBOSPAN-FM?style=social) | 2026 | Wang et al. · GAIR-NLP | 1.61B-parameter bidirectional RNA model with single-nucleotide tokenization and native 10,240-nt context; arXiv preprint |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **Evo 2** — Genome foundation model at billion-to-trillion-base scale | [paper](https://doi.org/10.1038/s41586-026-10176-5) · [code](https://github.com/ArcInstitute/evo2) ![Stars](https://img.shields.io/github/stars/ArcInstitute/evo2?style=social) · [project](https://arcinstitute.org/tools/evo) | 2026 | Arc Institute | Approximately 9T DNA tokens; up to 1M-base context |
| **GENA-LM / modernGENA** — Long-context genomic language models | [code](https://github.com/AIRI-Institute/GENA_LM) ![Stars](https://img.shields.io/github/stars/AIRI-Institute/GENA_LM?style=social) · [models](https://huggingface.co/AIRI-Institute) | 2025 | AIRI Institute & collaborators | Long-context DNA language-model family for genomic representation learning and downstream regulatory-genomics tasks |
| **JanusDNA** — Bidirectional DNA foundation model | [code](https://github.com/Qihao-Duan/JanusDNA) ![Stars](https://img.shields.io/github/stars/Qihao-Duan/JanusDNA?style=social) | 2025 | Duan et al. | DNA foundation model with bidirectional sequence modeling for genomic representation and prediction |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **AlphaGenome** — Regulatory genomics model and ecosystem | <br>- API: [project](https://deepmind.google.com/science/alphagenome) · [client](https://github.com/google-deepmind/alphagenome) ![Stars](https://img.shields.io/github/stars/google-deepmind/alphagenome?style=social)<br>- Research: [code](https://github.com/google-deepmind/alphagenome_research) ![Stars](https://img.shields.io/github/stars/google-deepmind/alphagenome_research?style=social)<br>- PyTorch port: [code](https://github.com/genomicsxai/alphagenome-pytorch) ![Stars](https://img.shields.io/github/stars/genomicsxai/alphagenome-pytorch?style=social) | 2025 | Google DeepMind; community port by GenomicsXAI | Expression, splicing, chromatin, TF binding, variant effects; the PyTorch port is unofficial |
| **DNA-Diffusion** — Diffusion model for synthetic regulatory DNA | [code](https://github.com/pinellolab/DNA-Diffusion) ![Stars](https://img.shields.io/github/stars/pinellolab/DNA-Diffusion?style=social) · [model](https://huggingface.co/ssenan/DNA-Diffusion) | 2025 | Pinello Lab | Generates 200-bp cell-type-specific regulatory elements; includes training/data-curation code, notebooks, and a Hugging Face checkpoint |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **Evo** — DNA foundation modeling from molecular to genome scale | [paper](https://www.science.org/doi/10.1126/science.ado9336) · [code](https://github.com/evo-design/evo) ![Stars](https://img.shields.io/github/stars/evo-design/evo?style=social) | 2024 | Nguyen et al. · Arc Institute & Stanford University | Long-context genomic model, generative DNA design |
| **RiNALMo** — RNA language model for sequence and structure-aware prediction | [code](https://github.com/lbcb-sci/RiNALMo) ![Stars](https://img.shields.io/github/stars/lbcb-sci/RiNALMo?style=social) · [weights](https://zenodo.org/records/15043668) | 2024 | Lbcb-SCI & collaborators | RNA foundation model trained on diverse transcript sequences for structure, function, and downstream RNA prediction tasks |
| **Caduceus** — Bi-directional equivariant long-range DNA modeling | [paper](https://arxiv.org/abs/2403.03234) · [code](https://github.com/kuleshov-group/caduceus) ![Stars](https://img.shields.io/github/stars/kuleshov-group/caduceus?style=social) | 2024 | Schiff et al. · Kuleshov Group | Reverse-complement-equivariant Mamba model for long-context DNA representation learning |
| **Nucleotide Transformer** — Building and evaluating robust genomic foundation models | [paper](https://www.nature.com/articles/s41592-024-02523-z) · [code](https://github.com/instadeepai/nucleotide-transformer) ![Stars](https://img.shields.io/github/stars/instadeepai/nucleotide-transformer?style=social) | 2024 | Dalla-Torre et al. · InstaDeep, NVIDIA & TU Munich | Genomic foundation model |
| **HyenaDNA** — Long-range genomic language model at single-nucleotide resolution | [paper](https://arxiv.org/abs/2306.15794) · [code](https://github.com/HazyResearch/hyena-dna) ![Stars](https://img.shields.io/github/stars/HazyResearch/hyena-dna?style=social) | 2023 | Nguyen et al. · Stanford University & collaborators | Subquadratic long-context DNA modeling with single-nucleotide tokenization |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **DNABERT** — Pre-trained bidirectional representations for DNA language | [paper](https://academic.oup.com/bioinformatics/article/37/15/2112/6128680) · [code](https://github.com/jerryji1993/DNABERT) ![Stars](https://img.shields.io/github/stars/jerryji1993/DNABERT?style=social) | 2021 | Ji et al. · Northwestern University & Stony Brook University | DNA language model, genome representation |

</details>

## Single-Cell & Omics Foundation Models

<details open>
<summary>Projects and papers</summary>

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **VCDesign** — Finite-budget intervention design for virtual cells | [paper](https://arxiv.org/abs/2612.33392) · [code](https://github.com/Boom5426/VCDesign) ![Stars](https://img.shields.io/github/stars/Boom5426/VCDesign?style=social) · [dataset](https://huggingface.co/datasets/Boom5426/VCDesign) | 2026 | Li et al. | arXiv preprint; ranks CRISPRi interventions under a finite budget using retrospective Perturb-seq outcomes; the repository uses custom license terms and the dataset license is not declared |
| **CellGemma** — Open foundation model for predicting cellular responses to perturbations | [announcement](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/) · [model](https://huggingface.co/google/cellgemma-e4b) · [report](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf) | 2026 | Google DeepMind | 1 December Google DeepMind release; built on Gemma 4 E4B and trained on more than 564 million cell states for drug, cytokine, CRISPR, and clinical-treatment response prediction |
| **PIE** — Perturbation-effect prediction across unseen contexts and datasets | [paper](https://doi.org/10.64898/2026.10.02.756297) · [code](https://github.com/ArcInstitute/pie) ![Stars](https://img.shields.io/github/stars/ArcInstitute/pie?style=social) · [data](https://huggingface.co/collections/arcinstitute/pie) | 2026 | Verma et al. · Arc Institute | bioRxiv preprint; predicts population-level gene-expression effects using curated knowledge and observed perturbation evidence; CC BY-NC-SA 4.0 |
| **CRNDiff** — Count-native diffusion for conditional single-cell generation | [paper](https://arxiv.org/abs/2609.31149) · [code](https://github.com/yuxuan-utokyo/CRNDiff) ![Stars](https://img.shields.io/github/stars/yuxuan-utokyo/CRNDiff?style=social) | 2026 | Qiu et al. | arXiv preprint under review at ICLR 2027; count-space diffusion with inference-time steering for generating cell-subpopulation distributions; public code is MIT-licensed |
| **LCD-CLIPR** — Latent causal diffusion for single-cell perturbation modeling | [paper](https://doi.org/10.1073/pnas.2602630123) · [code](https://github.com/larslorch/lcd-clipr) ![Stars](https://img.shields.io/github/stars/larslorch/lcd-clipr?style=social) | 2026 | Lorch et al. | PNAS; models single-cell perturbation responses with latent causal diffusion and CLIPR gene-causal interpretation |
| **UniVI** — Mixture-of-experts VAE for multimodal single-cell integration | [paper](https://doi.org/10.1101/gr.281431.125) · [code](https://github.com/ohsu-comp-bio/UniVI) ![Stars](https://img.shields.io/github/stars/ohsu-comp-bio/UniVI?style=social) | 2026 | Ashford et al. · Oregon Health & Science University | Genome Research; aligns paired and multimodal assays for cross-modal prediction, denoising, and reference-to-query mapping |
| **SCENE** — Interpretable cell-gene embeddings for single-cell RNA-seq | [paper](https://doi.org/10.64898/2026.09.12.750699) · [code](https://github.com/oscarmoeberg/SCENE) ![Stars](https://img.shields.io/github/stars/oscarmoeberg/SCENE?style=social) · [reproducibility](https://github.com/oscarmoeberg/SCENE-reproducibility) | 2026 | Moberg et al. · Technical University of Denmark | bioRxiv; graph representation learning with joint cell and gene embeddings from UMI counts |
| **scVision** — Vision foundation model for single-cell biology | [paper](https://arxiv.org/abs/2607.14163) · [project](https://islamlab.org/scvision/) | 2026 | Yesiloglu et al. · Islam Lab, Stanford Medicine | Interesting concept; Represent entire cell as an image and do processing on/with that image; pretrained on 72 million human cells; no public code repository located |
| **Stack** — In-context learning for single-cell perturbation prediction | [code](https://github.com/ArcInstitute/stack) ![Stars](https://img.shields.io/github/stars/ArcInstitute/stack?style=social) · [preprint](https://www.biorxiv.org/content/10.64898/2026.01.09.698608v1) | 2026 | Arc Institute | Single-cell foundation model; peer review pending |
| **STATE** — Predicting cellular responses to perturbations | [code](https://github.com/ArcInstitute/state) ![Stars](https://img.shields.io/github/stars/ArcInstitute/state?style=social) · [project](https://arcinstitute.org/tools/state) | 2025 | Arc Institute | Virtual-cell model for genetic, drug, and cytokine perturbations |
| **Tahoe-x1** — Perturbation-response foundation model for single-cell biology | [project](https://www.tahoebio.ai/) · [code](https://github.com/tahoebio/tahoe-x1) ![Stars](https://img.shields.io/github/stars/tahoebio/tahoe-x1?style=social) | 2025 | Tahoe Therapeutics & collaborators | Single-cell foundation model trained on large-scale perturbation data for cellular-response prediction and virtual-cell applications |
| **scGPT** — Toward building a foundation model for single-cell multi-omics using generative AI | [paper](https://www.nature.com/articles/s41592-024-02201-0) · [code](https://github.com/bowang-lab/scGPT) ![Stars](https://img.shields.io/github/stars/bowang-lab/scGPT?style=social) | 2024 | Cui et al. · University of Toronto | Single-cell, generative pretraining, multi-omics |
| **GeneCompass** — Knowledge-informed single-cell foundation model | [code](https://github.com/xCompass-AI/GeneCompass) ![Stars](https://img.shields.io/github/stars/xCompass-AI/GeneCompass?style=social) | 2024 | Yang et al. · Compass-AI collaborators | Uses biological knowledge graphs and gene-expression context for single-cell representation learning and perturbation-related tasks |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **Geneformer** — Transfer learning enables predictions in network biology | [paper](https://www.nature.com/articles/s41586-023-06139-9) · [code](https://huggingface.co/ctheodoris/Geneformer) | 2023 | Theodoris et al. · Harvard Medical School & Boston Children's Hospital | Gene network, transfer learning, single-cell |
| **Universal Cell Embeddings (UCE)** — Zero-shot foundation model for single-cell data | [code](https://github.com/snap-stanford/UCE) ![Stars](https://img.shields.io/github/stars/snap-stanford/UCE?style=social) | 2023 | Rosen et al. · Stanford University | Species- and tissue-agnostic cell embeddings from gene-expression profiles without task-specific fine-tuning |
| **scFoundation / xTrimoGene** — Large-scale single-cell representation learning | [paper](https://arxiv.org/abs/2311.15156) · [code](https://github.com/biomap-research/scFoundation) ![Stars](https://img.shields.io/github/stars/biomap-research/scFoundation?style=social) | 2023 | Hao et al. · BioMap & collaborators | Large pretrained models for single-cell gene-expression representation, imputation, perturbation, and downstream analysis |
| **CellPLM** — Pretrained cell language model | [code](https://github.com/OmicsML/CellPLM) ![Stars](https://img.shields.io/github/stars/OmicsML/CellPLM?style=social) | 2023 | Wen et al. · OmicsML | Cell-level pretraining for cell-type annotation, perturbation prediction, and cross-dataset transfer |

</details>

## Multi-modal / Foundation Models for Biology

<details open>
<summary>Projects and papers</summary>

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **OmniK** — Multimodal prediction of lysine post-translational modifications | [paper](https://doi.org/10.64898/2026.12.02.770747) · [code](https://github.com/Slightlyhug/OmniK) ![Stars](https://img.shields.io/github/stars/Slightlyhug/OmniK?style=social) · [dataset](https://zenodo.org/records/24533479) | 2026 | Peng et al. | bioRxiv preprint; combines sequence, structure, and graph features to jointly predict eight lysine PTM labels; versioned weights and data are public, but full benchmark inputs are not included |
| **CELLO** — Context-aware spatial transcriptomics from histology images | [code](https://github.com/zjgao02/CELLO) ![Stars](https://img.shields.io/github/stars/zjgao02/CELLO?style=social) · [dataset](https://huggingface.co/datasets/gaozijun/cello_data) · [model](https://huggingface.co/gaozijun/CELLO) | 2026 | CELLO project | Predicts per-cell expression from H&E tiles and cell locations; Virchow2-based checkpoint access is gated and subject to non-commercial terms |
| **BioReason** — Multimodal protein-function reasoning with GO-GPT | [paper](https://bioreason.net/paper) · [app](https://app.bioreason.net/auth?callbackUrl=https%3A%2F%2Fapp.bioreason.net%2F) | 2026 | BioReason team | Protein-function prediction, structured reasoning, functional summaries |
| **ProtNote** — Text-guided protein-function prediction | [paper](https://doi.org/10.1093/bioinformatics/btaf170) · [code](https://github.com/microsoft/protnote) ![Stars](https://img.shields.io/github/stars/microsoft/protnote?style=social) | 2025 | Char et al. · Microsoft | Multimodal protein-language model that uses free-form text for supervised and zero-shot function prediction; MIT code and reproducibility data |
| ![Highlight](https://img.shields.io/badge/-Highlight-orange) **ESM3** — Simulating 500 million years of evolution with a language model | [paper](https://doi.org/10.1126/science.ads0018) · [code](https://github.com/evolutionaryscale/esm) ![Stars](https://img.shields.io/github/stars/evolutionaryscale/esm?style=social) | 2025 | Hayes et al. · EvolutionaryScale | Multimodal, sequence-structure-function, generative |
| **MAMMAL** — Multi-modal biomedical foundation model | [paper](https://arxiv.org/abs/2410.22367) · [code](https://github.com/BiomedSciAI/biomed-multi-alignment) ![Stars](https://img.shields.io/github/stars/BiomedSciAI/biomed-multi-alignment?style=social) · [model](https://huggingface.co/ibm/biomed.omics.bl.sm.ma-ted-458m) | 2024 | Shoshan et al. · IBM Research | Unified promptable pretraining across proteins, small molecules, and single-cell gene expression |

</details>

## Skills and Agents

<details open>
<summary>Scientific skills and agents</summary>

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **Agents for Biology (a4b)** — Machine-checked agent-curated biology knowledge map | [code](https://github.com/Harlan144/Agents4Bio) ![Stars](https://img.shields.io/github/stars/Harlan144/Agents4Bio?style=social) · [data](https://github.com/Harlan144/Agents4Bio/releases/tag/map-latest) | 2026 | Harlan144 | Beta project compiling AI-agent paper extractions into a public SQLite knowledge map; schema, identifiers, and source grounding are checked, but those checks do not independently validate biological conclusions |
| **BindClaw** — Agent-assisted protein-binder design workflow | [project](https://research.nvidia.com/labs/dbr/assets/pages/bindclaw/) · [report](https://research.nvidia.com/labs/dbr/assets/pages/bindclaw/assets/bindclaw-paper.pdf?v=30d876408f) | 2026 | Cho et al. · NVIDIA Digital Biology Labs | NVIDIA technical report; agent-assisted search plus a human-guided wet-lab campaign (15/18 designs bound calcium-loaded calmodulin; 13/15 showed no detectable binding to the calcium-depleted form); no public code/data link found and peer-review status unverified |
| **ConTexture** — Self-evolving agentic system for spatial multi-omics analysis | [paper](https://doi.org/10.64898/2026.11.28.769826) · [code](https://github.com/anthony-qu/ConTexture) ![Stars](https://img.shields.io/github/stars/anthony-qu/ConTexture?style=social) | 2026 | Qu et al. · University of Pennsylvania & collaborators | bioRxiv preprint; CLI and web UI for spatial multi-omics analysis; CoAxBench is described in the paper, but no separate benchmark artifact or repository license was found |
| **Scientific Agent Skills** — Procedural knowledge library for research agents | [paper](https://arxiv.org/abs/2609.00065) · [code](https://github.com/K-Dense-AI/scientific-agent-skills) ![Stars](https://img.shields.io/github/stars/K-Dense-AI/scientific-agent-skills?style=social) | 2026 | Kassis et al. · K-Dense AI | Open Agent Skills library spanning genomics, cheminformatics, biomedical analysis, and scientific communication; the paper reports corpus measurements and no task-level evaluation |
| **Drug Discovery Agent Skills** — Agent skills for computational drug discovery | [code](https://github.com/K-Dense-AI/drug-discovery-agent-skills) ![Stars](https://img.shields.io/github/stars/K-Dense-AI/drug-discovery-agent-skills?style=social) · [release](https://github.com/K-Dense-AI/drug-discovery-agent-skills/releases/tag/v1.3.0) | 2026 | K-Dense AI | 37 interoperable skills spanning target discovery, chemistry, docking, simulation, ADMET, and therapeutic design |
| **NVIDIA BioNeMo Agent Toolkit** — Agent-callable skills for computational biology and drug discovery | [code](https://github.com/NVIDIA-BioNeMo/bionemo-agent-toolkit) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/bionemo-agent-toolkit?style=social) · [announcement](https://developer.nvidia.com/blog/run-nvidia-bionemo-nim-microservices-for-protein-structure-prediction-in-claude-science/) | 2026 | NVIDIA BioNeMo | Reusable skills and workflows for protein folding, docking, generative chemistry, genomics, protein design, and biomarker discovery |
| **PDBe MCP Servers** — Structural-biology data servers for model-context-protocol agents | [code](https://github.com/PDBeurope/PDBe-MCP-Servers) ![Stars](https://img.shields.io/github/stars/PDBeurope/PDBe-MCP-Servers?style=social) · [announcement](https://www.ebi.ac.uk/training/events/bringing-structural-biology-ai-exploring-pdbe-mcp-servers/) | 2026 | PDBe · EMBL-EBI | API, search, and graph MCP servers that expose PDBe structural-biology resources to scientific agents |
| **SpatialAgent** — Autonomous agent for spatial biology | [paper](https://www.biorxiv.org/content/10.1101/2025.04.03.646459v1) · [code](https://github.com/Genentech/SpatialAgent) ![Stars](https://img.shields.io/github/stars/Genentech/SpatialAgent?style=social) | 2025 | Wang et al. · Genentech & collaborators | Plan-act-conclude agent with 72 tools and 17 skill templates for spatial transcriptomics, single-cell RNA-seq, and molecular-biology workflows |
| **Google DeepMind Science Skills** — Scientific agent skills and tool integrations | [code](https://github.com/google-deepmind/science-skills) ![Stars](https://img.shields.io/github/stars/google-deepmind/science-skills?style=social) | — | Google DeepMind | Skills for AlphaGenome, AlphaFold DB, UniProt, genomics, chemistry, and scientific search |
| **SRAgent** — LLM-assisted SRA curation | [code](https://github.com/ArcInstitute/SRAgent) ![Stars](https://img.shields.io/github/stars/ArcInstitute/SRAgent?style=social) · [paper](https://www.biorxiv.org/content/10.1101/2025.02.27.640494v1) | 2025 | Arc Institute | Extracts metadata and discovers linked studies for atlas-scale biology |

</details>

## Datasets & Benchmarks

<details open>
<summary>Datasets and evaluation resources</summary>

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **XSoma3D** — 3D neuronal-soma segmentation dataset and benchmark | [paper](https://www.biorxiv.org/content/10.64898/2026.12.14.773853v1) · [dataset](https://doi.org/10.5281/zenodo.19812777) · [code](https://github.com/podtyazhki1337/3d-neurons-segmentation) ![Stars](https://img.shields.io/github/stars/podtyazhki1337/3d-neurons-segmentation?style=social) | 2026 | Pál et al. · HUN-REN Biological Research Centre & collaborators | bioRxiv preprint; annotated 240 volumetric stacks and 6,479 neuronal somata from rat, mouse, and human tissue for 3D segmentation benchmarking; code includes multiple model baselines and reproduction scripts |
| **cell-eval2** — Evaluation suite for perturbation models | [code](https://github.com/ArcInstitute/cell-eval2) ![Stars](https://img.shields.io/github/stars/ArcInstitute/cell-eval2?style=social) · [release](https://github.com/ArcInstitute/cell-eval2/releases/tag/v0.19.0) · [original code](https://github.com/ArcInstitute/cell-eval) | 2026 | Arc Institute | v0.19.0 adds support for panels without target genes and opt-in single-cell co-expression metrics. vcc2026 competition scores are unchanged; certain non-competition baselines require rebuilding |
| **Dream-Folding-Bench** — Protein-structure prediction by coding agents | [paper](https://arxiv.org/abs/2612.05675) · [benchmark](https://github.com/google-research/dream-folding-bench) ![Stars](https://img.shields.io/github/stars/google-research/dream-folding-bench?style=social) | 2026 | Zheng et al. · Google Research & collaborators | arXiv preprint; benchmarks coding agents on CASP targets with fixed compute budgets and open- and closed-book settings |
| **DogmaBench** — Execution-grounded benchmark for biomolecular research agents | [code](https://github.com/SeekBio/DogmaBench) ![Stars](https://img.shields.io/github/stars/SeekBio/DogmaBench?style=social) · [dataset](https://huggingface.co/datasets/SeekBio/DogmaBench) | 2026 | SeekBio team | Benchmark release v0.1.0; 46 tasks across DNA, RNA, protein, and cross-modal workflows with offline verifiers and released agent trajectories; no standalone paper found |
| **BEND 2.0** — Benchmarking the capabilities needed to design DNA | [paper](https://arxiv.org/abs/2611.03806) · [benchmark](https://github.com/MachineLearningLifeScience/BEND2) ![Stars](https://img.shields.io/github/stars/MachineLearningLifeScience/BEND2?style=social) · [dataset](https://huggingface.co/datasets/yhsure/BEND2) | 2026 | Bjerregaard et al. · University of Copenhagen, Technical University of Denmark & Novo Nordisk A/S | arXiv preprint; evaluates genomic models across eight DNA prediction and design tasks using five experimental datasets |
| **AlphaFold Protein Structure Database** | [dataset](https://alphafold.ebi.ac.uk/) · [announcement](https://www.ebi.ac.uk/about/news/technology-and-innovation/alphafold-database-adds-viral-protein-complexes-to-support-pandemic-preparedness/) | 2026 | EMBL-EBI & collaborators | Predicted structures with whole-proteome coverage; the 2026 update adds AI-predicted viral protein complexes for more than 2,800 viruses, and these predictions are hypothesis-generating, not experimental interaction evidence |
| **PLABench** — Leakage-controlled protein–ligand affinity benchmark | [paper](https://www.biorxiv.org/content/10.64898/2026.09.17.752433v1) · [code](https://github.com/BioinfoMachineLearning/PLABench) ![Stars](https://img.shields.io/github/stars/BioinfoMachineLearning/PLABench?style=social) · [data](https://zenodo.org/records/22716174) | 2026 | Wang & Cheng · University of Missouri | bioRxiv preprint; target-centric evaluation of sequence- and structure-based affinity models with released benchmark inputs, weights, predictions, and metrics |
| **Proteinbase** — Open protein-evaluation dataset | [dataset](https://huggingface.co/datasets/adaptyvbio/proteinbase) · [project](https://proteinbase.com/download) | 2026 | Adaptyv Bio | 2026-11-01 snapshot: 4,280 protein records with experimental and computational evaluation results; single unpartitioned corpus (not a train/test benchmark); ODC-By |
| **Virtual Cell Challenge 2026** — Benchmarking zero-shot generalization across cellular contexts | [paper](https://doi.org/10.1016/j.cell.2026.08.004) · [benchmark](https://virtualcellchallenge.org/) | 2026 | Arc Institute & collaborators | Cell; open benchmark for AI models predicting perturbation responses across cell contexts |
| **Terminal-Bench-Science** — Benchmark for AI agents on scientific workflows | [benchmark](https://www.terminal-bench-science.ai/) · [code](https://github.com/harbor-framework/terminal-bench-science) ![Stars](https://img.shields.io/github/stars/harbor-framework/terminal-bench-science?style=social) · [dataset](https://doi.org/10.5281/zenodo.22110253) | 2026 | Terminal-Bench-Science team · Stanford, Harbor & Laude Institute | Expert-curated agent tasks across scientific domains, including life-science workflows |
| **BixBench** — Benchmark for LLM-based agents in computational biology | [paper](https://arxiv.org/abs/2503.00096) · [code](https://github.com/Future-House/BixBench) ![Stars](https://img.shields.io/github/stars/Future-House/BixBench?style=social) · [dataset](https://huggingface.co/datasets/futurehouse/BixBench) | 2025 | FutureHouse & ScienceMachine | Open-ended bioinformatics tasks built from real-world analysis notebooks, with a public dataset and reproducible agent-evaluation harness |
| **ProteinGym** — Large-scale benchmarks for protein fitness prediction and design | [paper](https://doi.org/10.52202/075280-2810) · [code](https://github.com/OATML-Markslab/ProteinGym) ![Stars](https://img.shields.io/github/stars/OATML-Markslab/ProteinGym?style=social) · [benchmark](https://www.proteingym.org/) | 2023 | Notin et al. | NeurIPS; standardized deep-mutational-scanning and clinical-variant benchmarks for mutation-effect prediction |
| **OpenGenome2** — Genomic pretraining dataset | [dataset](https://huggingface.co/datasets/arcinstitute/opengenome2) | — | Arc Institute | Large all-domain-of-life genomic corpus used for Evo 2 |
| **Arc Virtual Cell Atlas** — Atlas-scale single-cell data platform | [code](https://github.com/ArcInstitute/arc-virtual-cell-atlas) ![Stars](https://img.shields.io/github/stars/ArcInstitute/arc-virtual-cell-atlas?style=social) · [project](https://arcinstitute.org/tools/virtualcellatlas) · [dataset](https://lamin.ai/laminlabs/arc-virtual-cell-atlas) | — | Arc Institute | Public data, Tahoe perturbation data, and challenge datasets |
| **SynGenome** — Synthetic-DNA dataset | [project](https://evodesign.org/syngenome/) | — | EvolutionaryScale | Large synthetic DNA resource generated with Evo |
| **Protein Data Bank (PDB)** | [dataset](https://www.rcsb.org/) | — | RCSB PDB | Experimental structures, gold-standard benchmark |
| **CASP** — Critical Assessment of Structure Prediction | [benchmark](https://predictioncenter.org/) | — | CASP community | Community benchmark, blind prediction |

</details>

## Tools, Libraries & Servers

<details open>
<summary>Tools, libraries, and servers</summary>

### Protein Structure Visualization

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **Mol\*** — Web-based molecular visualization and analysis | [viewer](https://molstar.org/viewer/) · [code](https://github.com/molstar/molstar) ![Stars](https://img.shields.io/github/stars/molstar/molstar?style=social) | — | Mol\* contributors | Web viewer + source; MIT-licensed WebGL toolkit for proteins, nucleic acids, ligands, experimental maps, and large molecular data |
| **PyMOL** — Molecular visualization and scripting | [project](https://pymol.org/) · [code](https://github.com/schrodinger/pymol-open-source) ![Stars](https://img.shields.io/github/stars/schrodinger/pymol-open-source?style=social) | — | Schrödinger | Desktop/offline installer + source; open-source viewer with scripting, publication-quality rendering, selections, surfaces, measurements, and analysis workflows |
| **ChimeraX** — Interactive molecular visualization and analysis | [project](https://www.rbvi.ucsf.edu/chimerax/) · [code](https://github.com/RBVI/ChimeraX) ![Stars](https://img.shields.io/github/stars/RBVI/ChimeraX?style=social) | — | UCSF RBVI | Desktop/offline installer + source; full-featured viewer for proteins, nucleic acids, maps, sequences, cryo-EM data, and volumes; free for academic, government, nonprofit, and personal use |
| **VMD** — Visual Molecular Dynamics | [project](https://www.ks.uiuc.edu/Research/vmd/) | — | University of Illinois Urbana-Champaign | Desktop/offline installer + source; free for academic and research use, especially for displaying, animating, and analyzing molecular-dynamics trajectories; commercial-use restrictions apply |
| **NGL Viewer** — Web-based molecular graphics | [project](https://nglviewer.org/ngl/) · [code](https://github.com/nglviewer/ngl) ![Stars](https://img.shields.io/github/stars/nglviewer/ngl?style=social) | — | NGL contributors | Web library + source; MIT-licensed WebGL toolkit for proteins, DNA/RNA, density volumes, trajectories, selections, animation, and embeddable JavaScript workflows |
| **3Dmol.js** — WebGL molecular visualization library | [project](https://3dmol.org/) · [code](https://github.com/3dmol/3Dmol.js) ![Stars](https://img.shields.io/github/stars/3dmol/3Dmol.js?style=social) | — | 3Dmol.js contributors | Web library + source; BSD-3-Clause JavaScript library for embedding interactive 3D views of proteins, nucleic acids, small molecules, trajectories, and volumes |
| **iCn3D** — Interactive 3D structure viewer | [project](https://www.ncbi.nlm.nih.gov/Structure/icn3d/) · [code](https://github.com/ncbi/icn3d) ![Stars](https://img.shields.io/github/stars/ncbi/icn3d?style=social) | — | NCBI | Web viewer + source; synchronized 3D, 2D interaction, and 1D sequence/annotation views with structure loading, alignments, contacts, and analysis |
| **Coot** — Macromolecular model building and visualization | [project](https://www2.mrc-lmb.cam.ac.uk/personal/pemsley/coot/) · [code](https://github.com/pemsley/coot) ![Stars](https://img.shields.io/github/stars/pemsley/coot?style=social) | — | Paul Emsley · MRC Laboratory of Molecular Biology | Desktop/offline installer + source; crystallographic model-building and validation with interactive structure/map views; mixed GPL/LGPL components |

### General Tools, Libraries & Servers

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **SynthID Bio** — Watermarking AI-generated protein sequences and structures | [paper](https://www.nature.com/articles/s41586-026-10965-y) · [code](https://github.com/google-deepmind/synthidbio) ![Stars](https://img.shields.io/github/stars/google-deepmind/synthidbio?style=social) | 2026 | Stutz et al. · Google DeepMind | Nature (2026); repository implements protein-sequence watermarking for ProteinMPNN. The paper also describes structure watermarking with fine-tuned AlphaFold 3; its weights are under separate non-commercial terms, and instructions point to the separate AlphaFold 3 repository |
| **FriendChip** — Single-cell growth analysis from bacterial microfluidic time-lapse microscopy | [code](https://github.com/cxen/FriendChip) ![Stars](https://img.shields.io/github/stars/cxen/FriendChip?style=social) · [release](https://doi.org/10.5281/zenodo.25181222) | 2026 | Xenophontos · IRCCS Humanitas Research Hospital | Config-first workflow for image preparation, segmentation, cell tracking, and lineage reconstruction with growth-rate and dose-response analysis; uses Omnipose and includes a Claude Code agent plugin |
| **Evo2-flash** — vLLM inference for the Evo 2 genome model | [code](https://github.com/evo-design/evo2_flash) ![Stars](https://img.shields.io/github/stars/evo-design/evo2_flash?style=social) · [announcement](https://arcinstitute.org/news/evo-2-in-context-learning) | 2026 | Evo Design | Software release; vLLM implementation for Evo 2 scoring, generation, and embeddings, with version-specific GPU and CUDA requirements |
| **BioMCP** — Biomedical CLI and Model Context Protocol server | [code](https://github.com/genomoncology/biomcp) ![Stars](https://img.shields.io/github/stars/genomoncology/biomcp?style=social) · [project](https://biomcp.org/) | 2026 | GenomOncology | Unified command surface and MCP server for literature, genes, variants, trials, drugs, diseases, pathways, proteins, and local study analytics; v0.9.0 released September 2026 |
| **BioNeMo Structure Prediction Pipeline** — Slurm workflow for protein structure prediction | [code](https://github.com/NVIDIA-BioNeMo/BioNeMo-Structure-Prediction-Pipeline) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/BioNeMo-Structure-Prediction-Pipeline?style=social) · [announcement](https://blogs.nvidia.com/blog/open-protein-dataset/) | 2026 | NVIDIA BioNeMo | Official Apache-2.0 GPU-accelerated workflow for protein structure prediction; supports containerized Slurm jobs and documents NVIDIA backend and hardware limits |
| **Fold-CP** — Context parallelism for biomolecular modeling | [paper](https://research.nvidia.com/labs/dbr/assets/data/manuscripts/fold_cp.pdf) · [code](https://github.com/NVIDIA-BioNeMo/boltz-cp) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/boltz-cp?style=social) | 2026 | NVIDIA BioNeMo | MIT-licensed, CUDA-focused distributed inference and training framework for Boltz-2 using data and context parallelism; proof-of-concept for multi-GPU large-complex modeling |
| **Boltz Community** — Community-maintained Boltz distribution | [code](https://github.com/Novel-Therapeutics/boltz-community) ![Stars](https://img.shields.io/github/stars/Novel-Therapeutics/boltz-community?style=social) · [PyPI](https://pypi.org/project/boltz-community/) | 2026 | Novel Therapeutics & community contributors | MIT-licensed fork with bug fixes, CI, and PyPI packaging; adds Apple Silicon MPS and Intel XPU support for upstream Boltz models, not a distinct prediction model |
| **BioNeMo Inference Runtime** — GPU-accelerated structure-prediction inference | [code](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime?style=social) · [project](https://docs.nvidia.com/bionemo/inference-runtime/overview/) | 2026 | NVIDIA BioNeMo | NVIDIA GPU-specific inference infrastructure for protein, nucleic-acid, and ligand structure-prediction models, with published speed and memory benchmarks |
| **nvMolKit** — GPU-accelerated molecular-computation library | [code](https://github.com/NVIDIA-BioNeMo/nvMolKit) ![Stars](https://img.shields.io/github/stars/NVIDIA-BioNeMo/nvMolKit?style=social) · [project](https://nvidia-bionemo.github.io/nvMolKit/) | 2026 | NVIDIA BioNeMo | NVIDIA CUDA-specific, RDKit-compatible infrastructure for molecular fingerprints, similarity, conformer generation, geometry relaxation, clustering, and substructure search |
| **Helical** — Framework for pretrained bio foundation models | [code](https://github.com/helicalAI/helical) ![Stars](https://img.shields.io/github/stars/helicalAI/helical?style=social) · [project](https://helical.readthedocs.io/) | 2026 | Helical team | Python framework for genomics, transcriptomics, and single-cell foundation models, with model cards, tutorials, and Helix-mRNA-v0 integration |
| **AlphaFast** — High-throughput AlphaFold 3 inference with GPU-accelerated MSA search | [paper](https://www.biorxiv.org/content/10.64898/2026.02.17.706409v1) · [code](https://github.com/RomeroLab/alphafast) ![Stars](https://img.shields.io/github/stars/RomeroLab/alphafast?style=social) | 2026 | Perry et al. · Romero Lab, Duke University | Drop-in AF3 framework replacing CPU-bound JackHMMER with GPU-accelerated MMseqs2 for high-throughput inference; bioRxiv preprint |
| **Proto** — Generative biology programming language | [paper](https://www.biorxiv.org/content/10.64898/2026.06.22.733870v1) · [project](https://proto.evodesign.org/landing) | 2026 | EvolutionaryScale / Arc Institute | Composes design primitives across DNA, RNA, proteins, ligands, and interactions |
| **Rosetta Foundry** — Infrastructure for protein design models | [project](https://rosettacommons.github.io/foundry/) · [code](https://github.com/RosettaCommons/foundry) ![Stars](https://img.shields.io/github/stars/RosettaCommons/foundry?style=social) | 2025 | Rosetta Commons · Institute for Protein Design | BSD-3-Clause framework providing shared training and inference tooling for RFD3, RF3, ProteinMPNN, and LigandMPNN |
| **Biotite** | [project](https://www.biotite-python.org/) · [code](https://github.com/biotite-dev/biotite) ![Stars](https://img.shields.io/github/stars/biotite-dev/biotite?style=social) | — | Biotite contributors | Computational structural biology library |
| **Biopython** | [project](https://biopython.org/) · [code](https://github.com/biopython/biopython) ![Stars](https://img.shields.io/github/stars/biopython/biopython?style=social) | — | Biopython contributors | General bioinformatics toolkit |

</details>

## Platforms & Model Hubs

<details open>
<summary>Platforms and model ecosystems</summary>

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **Open Targets Platform** — Target prioritization and evidence platform | [project](https://platform-docs.opentargets.org/) · [release](https://platform-docs.opentargets.org/release-notes.md#26.12) | 2026 | Open Targets consortium | Release 26.12 (3 December 2026) adds GPN-Star variant-effect scores and retrains the locus-to-gene model; it also adds electronically inferred mechanisms of action for clinical candidates |
| **PaddleHelix** — Bio-computing platform and model ecosystem | [project](https://paddlehelix.readthedocs.io/) · [code](https://github.com/PaddlePaddle/PaddleHelix) ![Stars](https://img.shields.io/github/stars/PaddlePaddle/PaddleHelix?style=social) | 2025 | PaddlePaddle / PaddleHelix team | Deep-learning platform for biological representation learning and multi-task prediction; includes the HelixFold family of protein structure models, including HelixFold3 |

</details>

## Labs, Companies & Communities

<details open>
<summary>Organizations and communities</summary>

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **Baker Lab** — University of Washington | [website](https://www.bakerlab.org/) | — | University of Washington | RFdiffusion, ProteinMPNN, RoseTTAFold |
| **EvolutionaryScale** | [website](https://www.evolutionaryscale.ai/) | — | EvolutionaryScale | ESM family |
| **Chai Discovery** | [website](https://www.chaidiscovery.com/) | — | Chai Discovery | Biomolecular structure and design |
| **Google DeepMind** | [website](https://deepmind.google/) | — | Google DeepMind | AlphaFold family |

</details>

## Recent Papers (unreviewed, bot-updated)

See [docs/staging/recent-papers.md](docs/staging/recent-papers.md). These
automatically discovered candidates are not part of the curated list until
reviewed by a maintainer or contributor.

## Related Awesome Lists

<details open>
<summary>Related lists</summary>

| Project / work | Links | Year | Authors / organization | Notes |
|---|---|---:|---|---|
| **Awesome-Bioinformatics** | [repository](https://github.com/danielecook/Awesome-Bioinformatics) | — | danielecook | General bioinformatics |
| **Awesome Protein Representation Learning** | [repository](https://github.com/LirongWu/awesome-protein-representation-learning) | — | LirongWu | Protein representation learning |
| **Awesome AI-based Protein Design** | [repository](https://github.com/opendilab/awesome-AI-based-protein-design) | — | OpenDILab | AI-based protein design |
| **Awesome Molecular Generation** | [repository](https://github.com/amorehead/awesome-molecular-generation) | — | amorehead | Molecular generation |

</details>

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md)
for the table entry format and guidelines before opening a PR.

This list is partly maintained by an automated scanner (every 2 days) that
proposes new papers via PR into [docs/staging/recent-papers.md](docs/staging/recent-papers.md).
See [scripts/README.md](scripts/README.md) for how it works.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, contributors have waived all copyright and
related rights to this work under [CC0](LICENSE).
