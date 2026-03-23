```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=Hisat
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=32
#SBATCH --mem=200G
#SBATCH --time=4-00:00:00
#SBATCH --output=Hisat%j.out
#SBATCH --error=Hisat%j.err
#SBATCH --mail-user=ss70339@uga.edu    # Where to send mail
#SBATCH --mail-type=ALL

#the required module are loaded 
module load HISAT2/2.2.1-gompi-2023a
module load SAMtools/1.18-GCC-12.3.0

#Path to the reference genome indices 
SWITCH_INDEX=/scratch/ss70339/RNAseqrawdatafinal/switchgrass_index/switchgrass_index
RUST_INDEX=/scratch/ss70339/RNAseqrawdatafinal/rust_index/pnovo_index

#aS All of the trimmed files are under the trimmed directory, we have to move to trimmed directory 
cd /scratch/ss70339/RNAseqrawdatafinal/trimmed

#Making a loop through all the paired trimmed reads
for f in *_trimmed.1.fastq.gz
do
    base=$(basename $f _trimmed.1.fastq.gz)
    echo "$base file is under progress"


     # Align to switchgrass genome
    hisat2 -p 32 --summary-file ${base}_switchgrass_summary.txt \
        -x $SWITCH_INDEX \
        -1 ${base}_trimmed.1.fastq.gz -2 ${base}_trimmed.2.fastq.gz \
        -S ${base}_switchgrass.sam

    #convert SAM to BAM
    samtools view -Sb ${base}_switchgrass.sam > ${base}_switchgrass.bam
    #Extract unmapped and high-quality mapped reads
    samtools view -h -b -f 4 ${base}_switchgrass.bam > ${base}_switchgrass_unmapped.bam
    samtools view -h -b -q 20 ${base}_switchgrass.bam > ${base}_switchgrass_filtered.bam
    #Sort and index
    samtools sort -@ 32 -o ${base}_switchgrass.sorted.bam ${base}_switchgrass.bam
    samtools index ${base}_switchgrass.sorted.bam


    #Align to rust genome
    hisat2 -p 32 --summary-file ${base}_pnovo_summary.txt \
        -x $RUST_INDEX \
        -1 ${base}_trimmed.1.fastq.gz -2 ${base}_trimmed.2.fastq.gz \
        -S ${base}_pnovo.sam
   #Comvert SAM to BAM 
   samtools view -Sb ${base}_pnovo.sam > ${base}_pnovo.bam

   #Extract unmapped and high-quality mapped reads 
   samtools view -h -b -f 4 ${base}_pnovo.bam > ${base}_pnovo_unmapped.bam
   samtools view -h -b -q 20 ${base}_pnovo.bam > ${base}_pnovo_filtered.bam

   #sorting and indexing
    samtools sort -@ 32 -o ${base}_pnovo.sorted.bam ${base}_pnovo.bam
    samtools index ${base}_pnovo.sorted.bam
done

grep "overall alignment rate" *_summary.txt


```