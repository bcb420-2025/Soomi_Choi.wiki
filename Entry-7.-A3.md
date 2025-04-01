# Assignment 3

**Date:** `r Sys.Date()`  
**Assignment:** Non-thresholded Gene Set Enrichment & Cytoscape Visualization  
**Student:** Soomi Choi

---

## Brief Overview of Work

In A3, I was able to explore non-thresholded gene set enrichment analysis (GSEA) using the full ranked gene list generated from differential expression analysis in A2. Since the original dataset only included 6 genes, I used a dummy ranking vector to simulate a full gene list and carry out the workflow end-to-end.

Key steps:

- Ranking genes using a logFC-based metric
- Running GSEA with the `fgsea` R package and MSigDB Hallmark gene sets
- Creating enrichment result files and a ranked gene list for Cytoscape input
- Visualizing results in Cytoscape with EnrichmentMap
- Annotating pathway networks and generating publication-ready figures
- Comparing the results to thresholded ORA from A2
- Exploring the top enriched pathway and discussing “dark matter” genes

---

## Challenges & Solutions

- Challenge 1: The dataset was too small (6 genes) for GSEA to work
- Solution 1: I generated a dummy ranked vector based on the MSigDB gene universe to simulate results

- Challenge 2: Cytoscape failed to parse enrichment input files
- Solution 2: Reformatted files in R to meet Enrichment Map’s exact structure

- Challenge 3: No edges appeared in the enrichment map
- Solution 3: Explained in the report that due to dummy/random data, there was low similarity between gene sets / This was expected outcome for demonstrating the pipeline

---

## Reflections

- GSEA offers richer biological insights compared to thresholded approaches
- Non-thresholded methods reduce arbitrary cutoff biases
- Cytoscape can turn abstract data into interpretable network visualizations
- Even with dummy data, I feel confident applying this GSEA + Cytoscape pipeline to larger, real-world datasets in future research projects.