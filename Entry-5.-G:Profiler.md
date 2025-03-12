# G:Profiler

## Objectives
- To perform functional enrichment analysis on the provided gene list using G:Profiler
- To identify biologically relevant pathways in Reactome, GO Biological Process, and WikiPathways
- To analyze the impact of gene set size filtering on results

---

## Methods

### 2.1 Data Sources & Parameters Used
- Query File: 'genelist.txt'
- Enrichment Sources: Reactome, GO Biological Process, and WikiPathways
- Multiple Hypothesis Correction: Benjamini-Hochberg

---

## 1. What is the top term returned in each data source? / 2. How many genes are in each of the above genesets returned?

| Data Source      |               Top Enriched Term               |     p-value     | Total Genes in Set |
|------------------|-----------------------------------------------|-----------------|--------------------|
|  **Reactome**    |      Immune System (REAC:R-HSA-168256)        | 1.039 x 10^(-76)|        2079        |
|  **GO-BP**       |         Immune Response (GO:0006955)          |1.230 x 10^(-148)|        2008        |
| **WikiPathways** | TYROBP causal network in microglia (WP:WP3945)| 1.474 x 10^(-21)|         60         |

---

## 3. How many genes from our query are found in the above genesets?

| Data Source      | Genes from Our Query |
|------------------|----------------------|
|  **Reactome**    |      218             |
|  **GO-BP**       |      256             |
| **WikiPathways** |       27             |

---

## 4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

**GO: Biological Process**:  
- 42 genes from query set
- 116 total genes in the term

**Reactome**:
- 46 genes from query set
- 181 total genes in the term

Filtering the gene sets (5-200 genes per set) significantly decreased the number of significant pathways.

---

## 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

1. Immunoreactive: strong immune cell infiltration, high expression of immune response genes
2. Proliferative: high cell cycle and proliferation-related genes
3. Differentiated: high expression of differentiation markers
4. Mesenchymal: enrichment in stroll and mesenchymal transition-related genes

Based on the results, I understand that the top enriched pathways are highly related to immune system activity since:
- GO:BP: Immune response
- Reactome: Immune system
- WikiPathways: TYROBP causal network in microglia

These results indicate strong immune system involvement, suggesting that the immunoreactive ovarian cancer subtype is the most likely subtype.

---

## References
- Raudvere, U., Kolberg, L., Kuzmin, I., Arak, T., Adler, P., Peterson, H., & Vilo, J. (2019). g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update). Nucleic Acids Research, 47(W1), W191–W198. https://doi.org/10.1093/nar/gkz369
- The Cancer Genome Atlas Research Network. (2011). Integrated genomic analyses of ovarian carcinoma. Nature, 474(7353), 609–615. https://doi.org/10.1038/nature10166
- Verhaak, R. G., Tamayo, P., Yang, J. Y., Hubbard, D., Zhang, H., Creighton, C. J., & Mills, G. B. (2013). Prognostically relevant gene signatures of high-grade serous ovarian carcinoma. The Journal of Clinical Investigation, 123(1), 517–525. https://doi.org/10.1172/JCI65833
- The Gene Ontology Consortium. (2021). The Gene Ontology resource: enriching a GOld mine. Nucleic Acids Research, 49(D1), D325–D334. https://doi.org/10.1093/nar/gkaa1113
- Jassal, B., Matthews, L., Viteri, G., Gong, C., Lorente, P., Fabregat, A., & D’Eustachio, P. (2020). The Reactome pathway knowledgebase. Nucleic Acids Research, 48(D1), D498–D503. https://doi.org/10.1093/nar/gkz1031