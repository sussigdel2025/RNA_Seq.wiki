```
#!/bin/bash
#SBATCH --partition=batch
#SBATCH --job-name=Hisat
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=32
#SBATCH --mem=200G
#SBATCH --time=4-00:00:00
#SBATCH --output=Hisat%j.out
#SBATCH --mail-user=ss70339@uga.edu    # Where to send mail
#SBATCH --mail-type=ALL

module load HISAT2/2.2.1-gompi-2023a
module load SAMtools/1.18-GCC-12.3.0
for fs in $(find -type f -name "*.fastq");
	do
	 echo "$fs file is under progress"
	 for f in $fs; do
	  var1=${f}
          output=${var1##*/}
	  echo "${output}"
	  hisat2 -p 32 -t --new-summary --summary /HisatSummary/${output}.txt -x /home/ys43664/reference_genomes/PanicumVirgatumV5_1/Panicum_virgatum_V5_1 -U ${f} -S SAM/${output}.sam
	  samtools view -Sb SAM/${output}.sam > BAM/${output}.bam
	  samtools view -h -b -f 4 BAM/${output}.bam > unmapped/unmapped_${output}.bam
	  samtools view -h -b -q 20 BAM/${output}.bam > FilteredBam/${output}.bam
         done
done

```