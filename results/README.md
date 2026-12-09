# ANALYSIS REFERENCES
 
## Data Dictionary

| Term                   | Full form                                                                               | Meaning in this project                               |
| ---------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| CD                     | Crohn's disease                                                                         | Target disease                                        |
| IBD                    | Inflammatory bowel disease                                                              | Parent disease category; KEGG pathway                 |
| PPI                    | Protein-protein interaction                                                             | Edge type in the network                              |
| MI score               | Molecular interaction score                                                             | IntAct confidence measure for each binary interaction |
| STRING                 | Search Tool for the Retrieval of Interacting Genes/Proteins                             | Source of the expanded network                        |
| KEGG                   | Kyoto Encyclopedia of Genes and Genomes                                                 | Source of pathway definitions and mapped sites        |
| Degree                 | Number of connections a node has                                                        | Topology metric                                       |
| Betweenness centrality | Share (fraction) of shortest paths between all node pairs passing through a node        | Topology metric                                       |
| Closeness centrality   | Reciprocal of the average shortest path length from a node to all other reachable nodes | Topology metric                                       |
| Hub                    | Node with high topology or crosstalk importance                                         | Candidate intervention point                          |
| Cross-validated hub    | Hub supported by both methods                                                           | Highest-confidence candidate                          |

---

## Methodology

### Step 1: Gene selection

Thirteen primary CD-associated genes were selected. Mapped each to its UniProt accession.

### Step 2: Interaction retrieval

Binary interactions were retrieved from UniProt. IntAct, retaining interactions with an MI score above 0.65 and supported by more than one experimental detection method. This resulted in a total of 77 proteins at that time.

### Step 3: Network construction

A STRING network was built at a confidence threshold of 0.400 (STRING v12.0). The network-construction option that returned 125 nodes and 1,621 edges. Of the 13 primary genes, 12 were connected in the network (except SIAE). The analysis used 77 input genes from IntAct.

### Step 4: Topology analysis

Cytoscape v3.9.0 was used to compute degree, betweenness centrality, closeness centrality, and related metrics on a 110-node network. Proteins ranking high across these metrics were flagged as topological hubs.

### Step 5: Pathway curation and enrichment

Pathway enrichment was performed, and the resulting pathways were curated from Reactome. Major pathways enriched include Interleukin-20 family signalling, Interleukin-6 signalling, Interleukin-12 family signalling. Reactome's "Include Interactors" option was not applied, because it would duplicate interactors already captured in the IntAct and STRING steps.

Eight KEGG pathways were selected for crosstalk analysis: IBD, JAK-STAT signalling, cytokine-cytokine receptor interaction, NOD-like receptor signalling, Toll-like receptor signalling, Th17 cell differentiation, Th1 and Th2 cell differentiation, and autophagy.

### Step 6: Crosstalk verification

Pairwise intersections of shared genes were computed across the eight pathways. The resulting crosstalk diagram was built and checked against these computed intersections.

### Step 7: Hub consolidation

A protein was classified as a hub if it ranked highly by topology, by pathway crosstalk, or by both. Proteins supported by both methods were designated cross-validated.

---

## Key Parameters

| Step | Heading            | Description                                                     |
| ---- | ------------------ | --------------------------------------------------------------- |
| 1    | Primary gene set   | 13 CD-associated genes                                          |
| 2    | Interaction filter | IntAct MI score > 0.65; multiple experimental detection methods |
| 3    | Network threshold  | STRING confidence 0.400; STRING v12.0                           |
| 3    | Network size       | 125 nodes, 1,621 edges                                          |
| 4    | Topology software  | Cytoscape v3.9.0                                                |
| 4    | Topology metrics   | Degree, betweenness centrality, closeness centrality           |
| 5    | Pathways analysed  | Eight KEGG pathways                                             |

> **Note:** Step 3 and Step 4 are not written as a table in the Methodology section above. This list is the only tabular summary of parameters.

---

## Limitations

- **No experimental validation.** All findings are computational predictions and must be confirmed in the laboratory.
- **Database dependence.** Interactions come from IntAct and STRING, which contain literature-biased and incomplete coverage. Under-studied proteins may be underrepresented.
- **Threshold sensitivity.** Results depend on the MI score (> 0.65) and STRING confidence (0.400) cutoffs. Different thresholds may change the hub list.
- **Network size discrepancy.** The STRING network has 125 nodes, while the Cytoscape topology analysis used 110 nodes. The valid reason of node reduction is unknown.
- **Manual curation.** Filtering thresholds and pathway selection involved user judgement, which introduces some subjectivity.

---
