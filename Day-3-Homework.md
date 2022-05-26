Today I'll need to map my Solenopsis reads I QC'd yesterday using bwa.

To start, I'll ssh back in, then cd to my homework directory.
>`ssh lmajeres@centaur.ag.utk.edu`<br>
>`cd /pickett_shared/teaching/EPP531_May2022/analyses/lmajeres-hw/`

Just like yesterday, I'll make a directory for today's homework to keep things tidy for myself.
>`mkdir 3_map`<br>
>`cd 3_map`

Next on the agenda, I need to get the workspace setup to use bwa like we did in class. We'll need to make an index of the genome for bwa to use. First, I'll make a directory for that genome index, and head in there.
>`mkdir solenopsis_index`<br>
>`cd solenopsis_index`

Taking a peek at the genome files we have for Solenopsis using
>`ls -lh /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome`<br>
These are the files bwa will use as the index, so let's link them all.<br>
>`ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta* .`

Let's back out of the index now that it's ready, and in the main day 3 homework directory, we'll link the file we need, the assigned reads.
>`cd ..`<br>
>`ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/SRR6922241_1.fastq`

Now we need to load the tools we need to run bwa.
>`spack load bwa`<br>
>`spack load samtools@1.9`

We are finally ready to run bwa. We will use this command:
>`bwa mem -t 6 \`<br>
`solenopsis_index/UNIL_Sinv_3.0.fasta \`<br>
`SRR6922241_1.fastq \`<br>
`| samtools view -bSh \`<br>
`| samtools sort  \`<br>
`-@ 6 \`<br>
`-o SRR6922241_sorted.bam`

Ok, we have our new sorted bam. Let's run flagstat.
>`samtools flagstat SRR6922241_sorted.bam > SRR6922241_sorted.stats`<br>
>`cat SRR6922241_sorted.stats`

We can see the number of reads mapped here. Lastly, we'll need to open the html of the fastqc from yesterday to get the number of reads present. To do this, I'll open a new instance of Powershell, cd into my downloads folder, and run:
>`scp lmajeres@centaur.ag.utk.edu:/pickett_shared/teaching/EPP531_May2022/analyses/lmajeres-hw/2_fastqc/results/SRR6922241_1_fastqc.html`

Now I can open that in my internet browser and find the number of reads! Hooray.