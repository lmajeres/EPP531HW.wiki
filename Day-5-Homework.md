For this last homework, I need to use SnpEff to annotate the variants of my Solenopsis set. Unfortunately, since I only have a total of like 140 variants, it is likely I won't see much at all from this with my file, but I will still run through it.

I will once again begin by creating a new directory to work in today.
>`mkdir 5_snpeff`<br>
`cd 5_snpeff`

Now I need to setup my workspace with the vcf's and vcf.idx's I made yesterday, as well as loading the correct version of java.
>`ln -s ../4_gatk/SRR6922241_SNP_filtered.vcf*`<br>
>`ln -s ../4_gatk/SRR6922241_Indel_filtered.vcf*`<br>
`spack load openjdk@11.0.8_10%gcc@8.4.1`

We will also need a reference genome that SnpEff can use. We can download that using
>`java -jar /pickett_centaur/software/snpEff/snpEff.jar download -v Solenopsis_invicta`

We should be ready to run SnpEff now. I'll use the command
>`java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Solenopsis_invicta -csvStats SRR6922241_SNP_SnpEff.csv -s SRR6922241_SNP_SnpEff.html SRR6922241_SNP_filtered.vcf > SRR6922241_SNP_SnpEff.vcf`<br>
`java -jar /pickett_centaur/software/snpEff/snpEff.jar eff Solenopsis_invicta -csvStats SRR6922241_Indel_SnpEff.csv -s SRR6922241_Indel_SnpEff.html SRR6922241_Indel_filtered.vcf > SRR6922241_Indel_SnpEff.vcf`

Sadly the genes.txt it output was empty aside from the header. By using
>`scp lmajeres@centaur.ag.utk.edu:/pickett_shared/teaching/EPP531_May2022/analyses/lmajeres-hw/5_snpeff/*.html .`

I was able to obtain the htmls SnpEff made. Looking at the SNP one, I was greeted with this:
![image](https://user-images.githubusercontent.com/106170740/170765900-d07371de-3384-43bb-878a-7f012ac5384b.png)
Impressive! An error for every input! Unfortunately, I think I will be unable to get any usable information from this, due to how I processed the data yesterday. But I did learn a lot from this class overall! And I know now that if I'm working with reduced representation sequencing to not use mark duplicates again!

Thanks again y'all! :)<br>
<e>![](https://media1.giphy.com/media/umn9FvwRlaRoUp2TKv/giphy.gif?cid=790b7611528cf367530f3193703036a944a438ad84e88d98&rid=giphy.gif)</e>