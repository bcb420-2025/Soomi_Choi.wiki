# Dataset Selection

## 1. Objective
To outline the process of obtaining an **RNA-seq Dataset** for Assignment 1, focusing on **inflammation in the gut**

---

## 2. Background
I'm interested in exploring transcriptomic changes in immune responses outside of cancer studies

The dataset selection was based on the following criteria:
- Homo sapiens
- Bulk RNA-seq
- Expression profiling by high-throughput sequencing
- Recent study (within last 5 years)
- Manageable sample size (10 - 100 samples)

---

## 3. Search Process

1. Navigated to [GEO Database](https://www.ncbi.nlm.nih.gov/geo/)
2. Used the following search query:
   ```
   "inflammation" AND "gut" AND "RNA-seq" AND "Homo sapiens" AND "expression profiling by high-throughput sequencing"
   ```
3. Applied manual filters:
   - Excluded single-cell RNA-seq
   - Prioritized datasets that aligned with criteria

After filtering, I found **GSE263125**

---

## 4. Dataset Overview
- **Accession Number**: [GSE263125](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE263125)
- **Title**: Macrophage-induced enteric neurodegeneration leads to motility impairment during gut inflammation
- **Organism**: Homo sapiens
- **Samples**: Human samples related to gut inflammation and neurodegeneration 
- **Publication Date**: Dec 31, 2024
- **Number of Samples**: 23

## 5. Next Steps
1. Download the dataset
2. Review metadata
3. Verify sample grouping & conditions
4. Prepare dataset for preprocessing

---

## 6. Conclusion
Waiting for Instructor's approval on the selected dataset