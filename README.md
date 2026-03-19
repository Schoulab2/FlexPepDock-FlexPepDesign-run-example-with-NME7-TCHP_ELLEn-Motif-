# FlexPepDock / FlexPepDesign run (example with NME7–TCHP_ELLEn Motif)

## Table of Contents

- [Overview](#overview)
- [1. Prepare structural template (AF3 model)](#1-prepare-structural-template-af3-model)
- [2. Isolate peptide and receptor in PyMOL](#2-isolate-peptide-and-receptor-in-pymol)
- [3. Rename objects](#3-rename-objects)
- [4. Define chains](#4-define-chains)
- [5. Remove ligands and ions](#5-remove-ligands-and-ions)
- [6. Export cleaned complex](#6-export-cleaned-complex)
- [7. Prepare working directory](#7-prepare-working-directory)
- [8. Create output folder](#8-create-output-folder)
- [9. Run FlexPepDock refinement](#9-with-nme7_chaina_ellen_chainb.pdb-input-structuret)
- [10. Inspect output files](#10-inspect-output-files)
- [11. Rank models](#11-rank-models)
- [12. Visualize top structures](#12-visualize-top-structures)
- [13. Result](#13-result)

---

## Overview

- The following example FlexPepDock run uses NME7 as receptor with TCHP-derived ELLEn peptide motif (DOI:  10.1038/s41467-024-46737-3:) as template binder.
- Template: AlphaFold3 (AF3) model.
- Software: PyMOL + Rosetta FlexPepDock
- Goal: Refine peptide–protein interaction and generate docked conformations

---

## 1. Prepare structural template (AF2 model)

An AlphaFold2 model of human NME7 and TCHP was used as the starting structure.

---

## 2. Isolate peptide and receptor in PyMOL

The ELLEn motif (peptide) and NME7 receptor were separated into individual objects.

---

## 3. Rename objects
PyMOL> set_name obj01, ellen
PyMOL> set_name obj02, nme7

---

## 4. Define chains
PyMOL> alter ellen, chain='B'
PyMOL> alter nme7, chain='A'

Output confirmed:

- ellen: 214 atoms modified
- nme7: 2983 atoms modified

---

## 5. Remove ligands and ions
remove not polymer

FlexPepDock does not support ligands or ions, so the complex was stripped for these components before export.

---

## 6. Export cleaned complex from PyMOL

Exported NME7_chainA_ELLEn_chainB.pdb

---

## 7. Prepare working directory

mkdir -p ~/my_project_folder/NME7_ELLEn
cd ~/my_project_folder/NME7_ELLEn

cp "/mnt/c/Users/kensch/OneDrive - Kraeftens Bekaempelse/Skrivebord/Projects/PhD project/Minibinders/NME7_ELLEn/NME7_chainA_ELLEn_chainB.pdb" .

---

## 8. Create output folder

mkdir -p flexpep_out/flexpep_out_2

---

## 9. Run FlexPepDock refinement with NME7_chainA_ELLEn_chainB.pdb input structure, chain B peptide binder template, refine perform high resolution refinement with input side-chain conformations as starting point, including peptide backbone refinement and side-chain optimization, and the generation of 2 refined models only (as an example). Results deposited in flexpep_out_2 folder
 
/home/kensch/Rosetta/rosetta.binary.linux.release-371/main/source/bin/FlexPepDocking.static.linuxgccrelease \
    -s NME7_chainA_ELLEn_chainB.pdb \
    -pep_chain B \
    -pep_refine \
    -ex1 -ex2aro \
    -use_input_sc \
    -nstruct 2 \
    -out:path:all ./flexpep_out/flexpep_out_2

---

## 10. Inspect output files

ls flexpep_out/flexpep_out_2

NME7_chainA_ELLEn_chainB_0001.pdb
NME7_chainA_ELLEn_chainB_0002.pdb

score.sc

---

## 11. Rank models

sort -nk2 score.sc | head

This lists the lowest-scoring models from the Rosetta score file.

---

## 12. Visualize top structures
pymol NME7_chainA_ELLEn_chainB_0001.pdb

Top-ranked models were inspected for peptide geometry, interface contacts, and steric clashes.

---

## 13. Result

- 2 refined peptide–protein structures were generated
- Output files were written to `flexpep_out/folder_TCHP_ELLEn/`
- Models were ranked using `score.sc`
- Top structures were selected for downstream structural analysis
<img width="644" height="2490" alt="image" src="https://github.com/user-attachments/assets/0ddf5565-1cd0-4df4-9635-6589c7fab9e5" />
