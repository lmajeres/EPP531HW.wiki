# Task 1: Make a homework folder

First, I must log in to centaur.
>`ssh lmajeres@centaur.ag.utk.edu`

Then, I need to move to the directory I'll be making my homework directory in.
>`cd /pickett_shared/teaching/EPP531_May2022/analyses`

Last step is making the directory.
>`mkdir lmajeres-hw`


# Task 2: Run fastqc on assigned Solenopsis read

I am guessing this directory will likely be used for future homework as well, so for my own sanity I will make a directory for today's homework within my homework directory.
>`mkdir 2_fastqc`<br>
>`cd fastqc`

I know my accession number for my assigned fastq, but I don't actually know the exact name of my file. I'll check what's in that folder.
>`ls /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta`

Now that I know what I'm looking for, I will create the symbolic link to my assigned read
>`ln -s /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/SRR6922241_1.fastq`

Great! Now when I check I have a cyan link to the fastq in my directory. Now let's do what we need to make our workspace ready to run fastqc, then run it.
>`spack load fastqc`<br>
>`mkdir results`<br>
>`fastqc -t 6 -o results SRR6922241_1.fastq`

That was pretty painless. The last step is to just copy the results to the shared folder.
>`cd results`<br>
>`cp * /pickett_shared/teaching/EPP531_May2022/raw_data/Solenopsis_invicta/fastqc`

Double checking with ls in that directory shows my files, so I should be good to go!!