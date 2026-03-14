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
    GO = paste(unique(GO), collapse = "; "),
    Best.hit.arabi.name = paste(unique(Best.hit.arabi.name), collapse = "; "),
    Best.hit.arabi.defline = paste(unique(Best.hit.arabi.defline), collapse = "; "),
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