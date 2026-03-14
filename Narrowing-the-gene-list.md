```
# Load required libraries
library(readxl) # readxl → read Excel file
library(dplyr) # dplyr → data manipulation
library(stringr) # stringr → string cleaning
library(writexl) # writexl → export Excel file

# 1. Read the gene list file
df <- read_excel("Try in R studio.xlsx")

# 2. Remove transcript isoform numbers
# Example:
# Pavir.1KG021100.1 → Pavir.1KG021100
# This ensures genes are compared at gene level
df <- df %>%
  mutate(gene_clean = str_remove(gene_idshort, "\\.\\d+$"))

# 3. Identify genes detected in each student dataset
sus_genes <- df %>%
  filter(Student == "Sus") %>%
  pull(gene_clean) %>%
  unique()

sami_genes <- df %>%
  filter(Student == "Sami") %>%
  pull(gene_clean) %>%
  unique()

# 4. Find shared genes between Sus and Sami
shared_genes <- intersect(sus_genes, sami_genes)

# Print counts
cat("Genes in Sus:", length(sus_genes), "\n")
cat("Genes in Sami:", length(sami_genes), "\n")
cat("Genes present in both:", length(shared_genes), "\n")

# 5. Keep only genes present in BOTH datasets
both_genes <- df %>%
  filter(gene_clean %in% shared_genes)

# 6. Collapse duplicates to one row per gene
# Combine comparisons and summarize DESeq statistics

final_table <- both_genes %>%
  group_by(gene_clean) %>%
  summarise(
    Comparisons = paste(unique(comp), collapse = ", "),
    baseMean = mean(baseMean, na.rm = TRUE),
    log2FoldChange = mean(log2FoldChange, na.rm = TRUE),
    pvalue = min(pvalue, na.rm = TRUE),
    padj = min(padj, na.rm = TRUE),
    .groups = "drop"
  )

# 7. Load switchgrass genome annotation file
annotation <- read.delim("Pvirgatum_516_v5.1.P14.annotation_info.txt")

# 8. Collapse annotation so each gene appears once
# Multiple transcripts → single gene annotation
annotation_unique <- annotation %>%
  group_by(locusName) %>%
  summarise(
    Pfam = paste(unique(Pfam), collapse = "; "),
    Panther = paste(unique(Panther), collapse = "; "),
    KOG = paste(unique(KOG), collapse = "; "),
    KO = paste(unique(KO), collapse = "; "),
    GO = paste(unique(GO), collapse = "; "),
    
    Best.hit.arabi.name = paste(unique(Best.hit.arabi.name), collapse = "; "),
    Best.hit.arabi.defline = paste(unique(Best.hit.arabi.defline), collapse = "; "),
    
    Best.hit.clamy.name = paste(unique(Best.hit.clamy.name), collapse = "; "),
    Best.hit.clamy.defline = paste(unique(Best.hit.clamy.defline), collapse = "; "),
    
    Best.hit.rice.name = paste(unique(Best.hit.rice.name), collapse = "; "),
    Best.hit.rice.defline = paste(unique(Best.hit.rice.defline), collapse = "; "),
    
    .groups = "drop"
  )

# 9. Merge the 74 shared genes with annotation
final_annotated <- final_table %>%
  left_join(annotation_unique, by = c("gene_clean" = "locusName"))

# 10. Confirm number of shared genes
cat("Final number of shared genes:", nrow(final_annotated), "\n")

# 11. Check if any genes lack GO annotation
missing_GO <- final_annotated %>%
  filter(is.na(GO))

print(missing_GO)

# 12. Export the final annotated gene table
write_xlsx(final_annotated,
           "74_shared_genes_with_annotation.xlsx")


```



started with two gene lists obtained from my analysis (Sus) and Sami’s analysis (Sami).

Because some genes appeared multiple times due to transcript isoforms (e.g., .1, .2), I first removed the isoform suffixes so that all transcripts belonging to the same gene were treated as a single gene.

I then generated unique gene lists for Sus and Sami separately.

Using these lists, I compared the two datasets and identified the intersection of genes present in both analyses.

From this comparison, there were 7,148 genes in the Sus dataset, 289 genes in the Sami dataset, and 74 genes shared between both datasets.

I filtered the dataset to retain only the 74 shared genes.

Since some genes appeared multiple times due to different comparisons, I collapsed duplicates so each gene appears once and combined all comparisons in which the gene appeared.

I summarized the DESeq2 statistics for each gene (baseMean, log2FoldChange, p-value, and adjusted p-value).

To understand the biological functions of these genes, I integrated functional annotation from the Switchgrass genome annotation file (Pvirgatum v5.1).

This annotation includes information such as Pfam domains, Panther classification, Gene Ontology (GO) terms, and the best Arabidopsis homologs.

The annotation file contains multiple transcripts per gene, so I first collapsed it to one annotation entry per gene before merging it with the 74 shared genes.

The final result is a table of 74 genes present in both analyses with their differential expression statistics and functional annotations, which I exported as an Excel file for further interpretation.