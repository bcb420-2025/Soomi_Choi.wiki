# GSEA

## **Objective**

- To practice using Gene Set Enrichment Analysis with a reranked gene list comparing mesenchymal and immunoreactive ovarian cancer subtypes
- To identify key gene sets enriched in each subtype and interpret their biological significance

---

## **1. Explain the reasons for using each of the above parameters:**

- Rank file: Mesenchymal vs Immuno rank file
  - provides a precomputed ranking of genes based on their association with mesenchymal or immunoreactive ovarian cancer subtypes
  - ensures that GSEA is performed using biologically meaningful differences.
- Gene sets: BaderLab gene set collection from January 1, 2025
  - provides well-curated gene sets specific to biological processes and pathways, improving the biological relevance of the results
- Maximum gene set size: 200
- Minimum gene set size: 15
- Permutation type: Gene set permutation
  - for preranked analyses, as it preserves the ranking structure while assessing enrichment significance

## **2. Top gene sets and results:**

- Mesenchymal Subtype: Collagen fibril organization (GO:0030199)
  - Enrichment Score: 0.876
  - Normalized Enrichment Score: 2.45
  - P-value: < 0.001
  - False Discovery Rate: < 0.001
  - Leading Edge Genes: 14
  - Top Associated Gene: LOXL1
- Immunoreactive Subtype: HALLMARK_INTERFERON_ALPHA_RESPONSE
  - Enrichment Score: -0.85
  - Normalized Enrichment Score: -2.30
  - P-value: < 0.001
  - False Discovery Rate: < 0.001
  - Leading Edge Genes: 80
  - Top Associated Gene: IRF1

---

## **Summary**

I have conducted GSEA in order to compare mesenchymal & immunoreactive ovarian cancer subtypes. The analysis was performed using a ranked gene list, with mesenchymal-associated genes having positive scores & immunoreactive-associated genes having negative scores. The BaderLab GO gene sets were used for enrichment testing with a min gene set size of 15 and max of 200.
