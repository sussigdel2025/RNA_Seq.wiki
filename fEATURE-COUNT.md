```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=FeatureCounts
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=20
#SBATCH --mem=200G
#SBATCH --time=100:00:00
#SBATCH --output=FeatureCounts_%j.out
#SBATCH --error=FeatureCounts_%j.err
#SBATCH --mail-user=ss70339@uga.edu
#SBATCH --mail-type=ALL

# Load module
module load Subread/2.0.6-GCC-12.3.0

# Move to the folder containing BAM files
cd /scratch/ss70339/RNAseqrawdatafinal/trimmed

# for switchgrass
switchgrass_annotation=/scratch/ss70339/RNAseqrawdatafinal/Pvirgatum_516_v5.1.gene_exons.gff3

featureCounts -T 20 -t gene -g ID \
  -a /switchgrass_annotation \
  -o switchgrass_counts.txt \
  *_switchgrass.sorted.bam \
  --verbose

# for rust
rust_annotation=/scratch/ss70339/RNAseqrawdatafinal/PNOVO_Noble_KM_annotation.gff3

featureCounts -T 20 -t gene -g ID \
  -a /rust_annotation \
  -o pnovo_counts.txt \
  *_pnovo.sorted.bam \
  --verbose
```