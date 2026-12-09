# PrINACrohn's

An in silico protein-protein interaction network and pathway-crosstalk analysis of Crohn's disease proteins to identify hub proteins as candidate targets for halting disease progression.

---
 
## Rationale

Crohn’s disease (CD) is a chronic, relapsing inflammatory bowel disease driven by genetic susceptibility, immune dysregulation, and impaired gut-microbiota handling.

GWAS have identified CD-associated genes, including NOD2, IL23R, ATG16L1, IRGM, and IRF5. However, their interactions and roles in disease-related pathways remain incompletely understood.

Research gap: Identifying how these proteins interact, influence immune and metabolic pathways, and form critical network junctions that may serve as therapeutic intervention points.

Project objective: Reconstruct the CD protein–protein interaction network using curated databases, identify hub proteins through network topology, and assess pathway crosstalk to prioritize potential therapeutic targets.

Validation: Computational cross-validation using independent network-topology and pathway-crosstalk analyses. Experimental testing and drug screening are beyond the scope of this study.

---

## Hypotheses

**Null Hypothesis (H₀):** Hub proteins in the Crohn's disease (CD) protein-protein interaction network do not differ from non-hub proteins in their participation in immune-pathway crosstalk. Their centrality scores reflect network topology alone.

**Alternate Hypothesis(H₁):** A subset of hub proteins occupies immune-signalling junctions shared across CD-associated pathways. These hubs are stronger candidates for therapeutic targeting than non-junction hubs.

---

## Workflow

UniProt → IntAct → STRING → Cytoscape → Reactome → KEGG

1. **Gene and protein identification:** 13 primary CD-associated genes, each mapped to their UniProt accession.
2. **Experimental interaction retrieval:** Binary interactions from IntAct, filtered by molecular interaction (MI) score and experimental detection method.
3. **Network expansion:** A STRING network built from the primary genes and their extended interactors.
4. **Topology analysis:** Network analysis in Cytoscape to compute centrality metrics for each node.
5. **Pathway analysis:** Pathway enrichment and manual curation of eight Kyoto Encyclopedia of Genes and Genomes (KEGG) pathways.
6. **Crosstalk analysis:** Identification of shared genes between pathway pairs, verified computationally.
7. **Hub consolidation:** Proteins supported by both methods are classified as cross-validated hubs; others as single-method hubs.

---

## Results: Hub Proteins

Seven hub proteins were identified across the two methods.

**Cross-validated hubs (Topology and Pathway derived):**

- **STAT1** (Signal transducer and activator of transcription 1): primary hub, present in 6 of 8 pathways.
- **IL-6** (Interleukin-6): primary hub, present in 6 of 8 pathways.

**Topology-confirmed hubs:**

- **STAT3** (Signal transducer and activator of transcription 3)
- **JAK1** (Janus kinase 1)
- **IFNG** (Interferon gamma)

**Pathway-regulatory hubs:**

- **RELA** (RELA proto-oncogene, NF-κB subunit; also called p65)
- **IL12B** (Interleukin-12 subunit beta)

---

## Conclusion

The analysis connects CD-associated genes into an integrated protein network, identifying seven hubs. STAT1 and IL-6 emerge as key candidates, supported by both network topology and pathway crosstalk. Their positions at immune-signalling junctions indicate possible roles in disease progression; thus, they can be potential therapeutic targets to stop disease progression. Experimental testing and inhibitor screening are the next steps for validation.

---
