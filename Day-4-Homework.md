# Step 1: Setup
Just like I have previously, I will begin by logging on, cd'ing to my homework folder, and creating a new directory for today's task.
>`mkdir 4_gatk`<br>
>`cd 4_gatk`

Next I will need to set up my workspace. In order, I'll be loading Java and Samtools, softlinking the bam I created yesterday, as well as the reference genome.
>`spack load /3gzrtef`<br>
>`spack load /r67soln`<br>
>`ln -s ../3_map/SRR6922241_sorted.bam`<br>
>`ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta`

Before I can begin, I also need to make a reference for GATK to use.
>`/pickett_centaur/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R UNIL_Sinv_3.0.fasta`<br>
>`samtools faidx UNIL_Sinv_3.0.fasta`

We now have a .dict and .fai file in our directory in addition to the softlinks. However, this bam isn't ready to just throw into GATK. Let's do some processing.

# Step 2: Preparing bam for GATK
To start, let's add read groups to the bam. To do this, we'll need to know what the line headers for each read are called. To do this, I run
>`head -n1 /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/SRR6922241_1.fastq | cut -f 1 -d ' '`

The output it gives me is @6_2307_12951_39449_forward/1. This felt really long to me, so I checked less (also I couldn't remember exactly what part we were supposed to use here...) It looks like the shared code between all reads is @6_2307_, then the rest was specific to the read. Lav's command as an example gave @SRR7774171.1, and his all contain @SRR7774171.#
Based on this context, I *THINK* I can just give it the entire thing as the RGPU... But if that's wrong I'm sorry ): Maybe you guys should update the wiki, just for future reference if someone else needs to do this. I'd also suggest making the for loop you have at the start of Day 3 more human readable, or leave some explanation there for how it's supposed to work again.

Back to the assignment, I'm going to try running the command to make read groups now.
>`java -jar /pickett_centaur/software/picard-2.27.1/picard.jar \`<br>
`                AddOrReplaceReadGroups \`<br>
`                I=SRR6922241_sorted.bam \`<br>
`                O=SRR6922241_read_groups.bam \`<br>
`                RGSM=SRR6922241\`<br>
`                RGLB=SRR6922241 \`<br>
`                RGPL=illumina \`<br>
`                RGPU=@6_2307_12951_39449_forward/1`

I hope that worked right! It did make a new bam, so I am going to proceed with it. Next on the agenda, we need to index the read_groups.bam with samtools.
>`samtools index SRR6922241_read_groups.bam`

Now we can mark and sort duplicates using GATK and we *SHOULD* have a bam that's ready to start variant calling.
>`/pickett_centaur/software/gatk-4.2.6.1/gatk MarkDuplicatesSpark \`<br>
`        -I SRR6922241_read_groups.bam \`<br>
`        -M SRR6922241_metrics_dup.txt \`<br>
`        -O SRR6922241_sorted_dup_reads.bam`

# Step 3: Base Recalibration
This first pass of variant calling will be used for base recalibration.
>`/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \`<br>
>`        -R UNIL_Sinv_3.0.fasta \`<br>
>`        -I SRR6922241_sorted_dup_reads.bam \`<br>
>`        -O SRR6922241_Variant_raw.vcf`

Looks like it worked! 
Comparing with my work from yesterday and today... I started with a sorted_dup_reads.bam that was 3.3Mb and produced a Variant_raw.vcf that was 351kb with the cacao data. But with my Solenopsis data, I had a sorted_dup_reads.bam that's 80Mb, but wound up with a Variant_raw.vcf only 41kb in size. This is weird to me. But as far as I can tell, it seems to be a normal vcf. I assume the sample I'm working with may just differ less from the reference genome.

Next, I'll need to separate out and process the SNPs and indels.
>Separating SNPs<br>
`/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \`<br>
`       -R UNIL_Sinv_3.0.fasta \`<br>
`        -V SRR6922241_Variant_raw.vcf \`<br>
`        -select-type SNP \`<br>
`        -O SRR6922241_SNP_raw.vcf`<br><br>
Processing SNPs<br>
`/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \`<br>
`        -R UNIL_Sinv_3.0.fasta \`<br>
`        -V SRR6922241_SNP_raw.vcf \`<br>
`        -O SRR6922241_SNP_filtered.vcf \`<br>
`        -filter-name "QD_filter" -filter "QD < 2.0" \`<br>
`        -filter-name "FS_filter" -filter "FS > 60.0" \`<br>
`        -filter-name "MQ_filter" -filter "MQ < 40.0" \`<br>
`        -filter-name "SOR_filter" -filter "SOR > 4.0"`<br><br>
Separating indels<br>
`/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \`<br>
`        -R UNIL_Sinv_3.0.fasta \`<br>
`        -V SRR6922241_Variant_raw.vcf \`<br>
`        -select-type INDEL \`<br>
`        -O SRR6922241_Indel_raw.vcf`<br><br>
Processing indels<br>
`/pickett_centaur/software/gatk-4.2.6.1/gatk VariantFiltration \`<br>
`        -R UNIL_Sinv_3.0.fasta \`<br>
`        -V SRR6922241_Indel_raw.vcf \`<br>
`        -O SRR6922241_Indel_filtered.vcf \`<br>
`        -filter-name "QD_filter" -filter "QD < 2.0" \`<br>
`        -filter-name "FS_filter" -filter "FS > 200.0" \`<br>
`        -filter-name "SOR_filter" -filter "SOR > 10.0"`

Phew! That's a lot of code. We're not done yet though. Next step is to make new files just keeping the variants that passed the filter, then build the recalibration table.
>`/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \`<br>
`        --exclude-filtered \`<br>
`        -V SRR6922241_SNP_filtered.vcf \`<br>
`        -O SRR6922241_BR_SNP_filtered.vcf`<br><br>
`/pickett_centaur/software/gatk-4.2.6.1/gatk SelectVariants \`<br>
`        --exclude-filtered \`<br>
`        -V SRR6922241_Indel_filtered.vcf \`<br>
`        -O SRR6922241_BR_Indel_filtered.vcf`<br><br>
`/pickett_centaur/software/gatk-4.2.6.1/gatk BaseRecalibrator \`<br>
`        -R UNIL_Sinv_3.0.fasta \`<br>
`        -I SRR6922241_sorted_dup_reads.bam \`<br>
`        --known-sites SRR6922241_BR_SNP_filtered.vcf \`<br>
`        --known-sites SRR6922241_BR_Indel_filtered.vcf \`<br>
`        -O SRR6922241_Recalibration_data.table`

That went pretty smoothly. Now I'll use this table to recalibrate!
>`/pickett_centaur/software/gatk-4.2.6.1/gatk ApplyBQSR \`<br>
`        -R UNIL_Sinv_3.0.fasta \`<br>
`        -I SRR6922241_sorted_dup_reads.bam \`<br>
`        -bqsr SRR6922241_Recalibration_data.table \`<br>
`        -O SRR6922241_BR_reads.bam`

Now we are ready for the final step...

# Step 4: Variant Calling
I'm gonna run this in a screen in case this takes awhile.
>`screen -S GATK`
`/pickett_centaur/software/gatk-4.2.6.1/gatk HaplotypeCaller \`<br>
`        -R UNIL_Sinv_3.0.fasta \`<br>
`        -I SRR6922241_BR_reads.bam \`<br>
`        -O SRR6922241_BR_Variant_raw.vcf \`<br>
`        -ERC GVCF`

Looks like it's running ok, so I will detach with Ctrl-AD and check on it tomorrow!

Update: I need to see how many SNPs and Indels I had before and after filtering. To see how many SNPs or Indels are present, I use
>`grep -v "#" SRR6922241_xxx.vcf | wc -l`<br>
Running this respectively on SNP_raw, Indel_raw, SNP_filtered, and Indel_filtered.

Unfortunately, I was NOT supposed to mark duplicates, and I lost a TON of variants. So I had 118 SNPs and 22 Indels, with none removed by filtering.