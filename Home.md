Welcome to the Genome-Wide-CRISPR-Guide-Construction wiki!

To demo. the library construction pipeline, use the following I/O sequences (NOTE: This does not use the same library from start to finish, separate sets of files are used to demonstrate the utility of each script, but a library can be generated from start to finish with this pipeline.) 

This pipeline creates a guide RNA library for CRISPR Cas9 based activation tools (4 guides are created for every extracted promoter sequence.) 

# Pull out your sequences from the human genome, from the UCSC Genome Browser

Generate your list of promoter sequences (final output example: lncRNA UCSC pos strand human promoter extractions.txt) by following these instructions - https://wiki.hpcc.msu.edu/display/Bioinfo/UCSC+Extracting+Sequences

For this library, I chose the nucleotides located 50-1000 bp upstream of the transcriptional start site (TSS) of all the lncRNAs we were interested in, as this the optimal region to locate guides for gene activation.  

# Create a more parseable version of your extracted sequences

To create a parseable sequence list, open the Library Input Construction.py file, and include "lncRNA UCSC pos strand human promoter extractions.txt" as the file to open, and include "lncRNA pos strand human promoter library.txt as the file to write. 

Once the script is run, it will generate the "lncRNA pos strand human promoter library.txt" file in your current directory, and you can compare this with the one I've generated and deposited in the repository. 

# Pull out the guide RNA sequences

I chose to start from the TSS and identifying subsequent 20nt sequences that are upstream of an appropriate identified NGG PAM motifs (please look up CRISPR Cas9 genome editing, specifically with the S. pyogenes variant, if you are unfamiliar with these terms.)

To demo. this portion of the pipeline, open Guide Design Final.py and include "Figure 2 Library Targets 6-6-14.csv" as the file to open, and "Activator Library Targets 6-6-14.txt" as the file to write. Once the script is run, the file "Activator Library Targets 6-6-14.txt should show up in your current directory. It should match the version of the file I have deposited in repository. 

# Filter and append your guide RNA sequences

If this library is going to be used for oligonucleotide chip synthesis to create a physical guide RNA library, you need to ensure that all guides containing internal cloning restriction sites, and degenerate bases are removed from the library. In order to demo. this process, open Library design - filter and append.py, and include "Mouse lincRNA Library 1.3.txt" as the file to open, and "Mouse lincRNA library 1.3 filtered and appended.txt" as the file to write. Once the script is run, the file "Mouse lincRNA library 1.3 filtered and appended.txt" will be present in your current working directory. You can confirm whether this file matches the output I have deposited, with the same file name. 

All the best with your library construction. 

Note: this pipeline does not take into account "off-target" activity of guides, because 1) the off-target activity of an activation based system is non-permanent, as opposed to cutting, so the end result is likely benign 2) the likelihood of a gRNA having an effective off target site in the sensitive 500 bp window directly upstream of a TSS in a 3.2 billion base pair genome is negligible. 





