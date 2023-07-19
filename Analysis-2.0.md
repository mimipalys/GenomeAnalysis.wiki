`_**# Genome wiki**_`

`_**# Welcome to the GenomeAnalysis Analysis page :)**_`

***

# introduction

Leptospirillum ferriphilum is a gram-negative chemolithoautotrophic acidophile, or bacteria that prefers acidic, metal-rich environments with moderate temperatures. This bacteria can fix CO2 as a carbon source and is an iron oxidizer, which means it utilises ferrous iron (Fe2+) as an electron donor to produce ferric iron (Fe3+) [1]. Here, I'm going to extensively examine the Leptospirillum ferriphilum, analyse it, and compare the findings to the analysis's source material.

# Project Plan

the structure of the analysis mainly followed the [Flow Chart](https://github.com/mimipalys/GenomeAnalysis/wiki/Project-Wiki#flow-chart) from the project plan. I decided my work into 4 main categories which I followed respectively: Assembly (blue), Illumina (yellow), Sequencing (red), Aligner (green).

I also stored my Analysis results from running the scripts into 2 main section: Genome Assembly, which includes genome assembly, evaluation, annotation, and comparison; and differential expression, which includes quality control, trimmed reads, quality plots, read counts.


***

# DNA assembly

## Assembly:
As mentioned before, I first started with assembly from the first phase by using Canu. The data that was used to assemble the reads from the PacBio sequencing data provided by the paper of the L. ferriphilum. bacteria. Canu is a de novo whole-genome shotgun (WGS) assembler specially designed for long-read sequencing technologies. Canu is known for assembling reads into contigs, performing a quality assessment and trimming the reads of any low-quality regions before assembling. To initiate the assembly process, I directly utilized the raw reads with the following [command](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/canu.sh) [2][3].

This is the breakdown of the command I used for Canu:

`canu \
-p lferriphilum \
-d $OUTPUT \
useGrid=false \
genomeSize=2.4m \
-pacbio $INPUT`

`-p: is used to specify the prefix or name of the assembly project. In this case, it is set to "lferriphilum".`

`-d: is used to specify the output directory where the Canu assembly results will be stored.`

`useGrid=false: the command is configured to run the assembly process locally instead of using a distributed computing grid.`

`genomeSize=2.4m: This option is used to provide an estimate of the genome size to Canu. I put 2.4m which was obtained from the paper.`

`-pacbio: This option indicates that the input data is raw PacBio long reads in FASTQ format (aka $INPUT).`


## Evaluation:
After I have finished with the assembly process, the next step was to evaluate the quality of that assembly. The reason behind the evaluation is to determine if any further reassembly or rechecking is necessary. Several tools and software can be used to evaluate the quality of that assembly. I decided to use both the QUAST tool and MUMerplot [2].


### QUAST

The Quast tool stands for Quality Assessment Tool. It is used to evaluate genome assemblies by computing various metrics. QUAST can work both with and without a reference genome to compare with and accepts multiple assemblies. I worked with a reference genome [4]. You can view my QUAST code by clicking [Here](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/quast.sh).
The following is a breakdown of the code I used:
`quast.py \`
`$INPUT \`
`-R $REF \`
`-o $OUTPUT \`
`--gene-finding`

`quast.py: This command invokes the QUAST software for performing the evaluation. Then followed it with the input destination.`

`-R $REF: This option specifies the reference genome file destination to be used for comparison during the evaluation.`

`-o $OUTPUT: This option specifies the output directory destination where the QUAST evaluation results will be saved.`

`--gene-finding: This option enables gene finding during the QUAST analysis.`

In short, the program will align the assembly against the reference genome for analysis. Then output it in the given destination where it will generate various files and reports in that directory. When looking at the files, it outputted various different files. These included PDFs and plot files. I found 2 plot files which were interesting to me: The cumulative length plot, and the GC content plot.

_**The cumulative length plot:**_
The cumulative length plot is a graphical representation used to visualize the cumulative length of DNA sequences or contigs in a genome assembly. This plot is commonly used in genomics and bioinformatics to assess the completeness and continuity of genome assemblies [5]. In the figure below the plot shows the similarity in kilobase pairs (kbp) between the contigs obtained from the Canu genome assembly and the reference genome. It can be concluded that the cumulative length of the contigs closely matches that of the reference genome. This shows that the assembly is of high quality because there isn’t a big difference in the overall length of the contigs. There the assembly from Canu can be concluded as reliable.

![](https://user-images.githubusercontent.com/65960805/239136477-76d351b7-48ba-4da8-b48a-bc9d97ff48a6.png)
`Figure.1.1 The cumulative length plot`


We can also double-check that by viewing the other plot, let's check The GC content plot.

_**The GC content plot:**_
 is the total number of G and C nucleotides in the assembly, divided by the total length of the assembly [4]. As it can seen from the figure below that the contig is also aligned almost perfectly with the reference genome, therefore also agreeing with The cumulative length plot that the assembly from Canu can be concluded as reliable.


![](https://user-images.githubusercontent.com/65960805/239137193-c0bdb2fe-946a-4f2f-a2d5-e13f4bb16cc4.png)
`Figure.1.2 The GC content plot`


I didn’t stop there with the evaluation I continued by also applying the MUMerplot for further analysis of the evaluation.

### MUMerplot

Mummerplot is a script utility that translates output from Mummer, Nucmer, Promer, or Show-Tiling into a format appropriate for plotting with Gnuplot. A sequence is placed out on each axis in an alignment dot plot, which plots a point at each location where the two sequences exhibit similarity. You can click [here] to view my code for MUMerplot [6].

The following is a breakdown of the code I used:

`mummerplot \`
`mummer -mum -b -c \`
`$REF \`
`$INPUT \`
`> $OUTPUT/lferriphilum.mums`

`mummer: This is the name of the tool or program being executed.`

`-mum: used to specify the mode of operation for the "mummer" tool i.e. maximal unique matches.`

`-b: used to enable the output of the alignment breakpoints for the identified MUMs.`

`-c: used to enable the cluster output format.`

Basically, the code aligns the reference file to the input file and outputs it in the directory given which includes the png file which we want to analyse.

The figure below shows the dot plot made from running mummerplot. The plot shows both the reference and the assembly. The blue represents the forward matches and the red represents the reverse matches. I was comparing my plot to some of my colleagues and found that my plot is different from some of my colleagues as in my results was the opposite from from what they got. The reason here it's because the way I compared my 2 genomes I put them in the opposite order then theirs hens the reverse plot. In a sense I got an assembly of the reverse strand; where normally the red represents the forward matches and the blue represents the reverse matches. so its showing in my plot the reverse strand instead of the forward strand. All in all, we can see from the plot has an almost perfect alignment looking at the forward matches. the MUMerplot analysis that we did agrees with our Quast analysis meaning that the assembly from Canu can be concluded as reliable.

![](https://user-images.githubusercontent.com/65960805/239138263-554be8b1-0b74-468f-a5c6-9c917a655908.png)
`Figure.1.3 mummer dot plot`

## Annotation:
## Prokka
The final part of the first phase is the annotation. is the process of identifying features of interest in a set of genomic DNA sequences, and labelling them with useful information. Basically, This step is to predict what genetic elements it encodes. The goal here is to find the biological information within those elements [2]. For the annotation part, I decided to use Prokka as a tool to annotate my genome. Prokka integrates many bioinformatics tools and datasets to predict and annotate genes and other genomic traits, automating the genome annotation process. It provides structural and functional annotation, giving important details about a prokaryotic genome's genetic makeup and probable biological purposes [2][7].

Here’s a breakdown of my [code](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/prokka.sh) that I used for Prokka:

`prokka --outdir $OUTPUT --prefix prokka_combined $INPUT`

`prokka: This command invokes the Prokka software for genome annotation.`

`--outdir: specifies the output directory where the annotation results will be saved.`

`--prefix: sets the prefix for the output files as prokka_combined.`

Basically when executing the Prokka command it will annotate the inputted file and then output it in a directory. the directory has a couple of files most notable is the table file that’s gonna be used later on to compare the results to the paper results.


***

# Pre Processing and Quality control Reads

The second phase is processing the RNA reads. the reason why we use preprocessing before continuing with any kind of analysis is because it's not the best to use raw data since some reads may have suboptimal quality, potentially leading to errors in subsequent analyses. In this part we will assess the quality of our reads then trim them and compare both reads to conclude the most optimal option to proceed with.

## Fast QC:
I used here FastQC tool to check the quality of my reads. With FastQC, high throughput sequencing pipelines' raw sequence data may easily undergo some quality control tests. Before performing any additional analysis, it offers a modular collection of analyses that you can use to get a fast sense of if your data has any issues that you should be aware of.

_FastQC's primary tasks include:_
* importing data from any variation of BAM, SAM, or FastQ files

* giving you a brief review to let you know where areas there could be issues

* Providing Tables and graphs that output rapid summaries of your data

* Exporting results to a permanent HTML report

* Enabling automatic report production, offline operations are used instead of the interactive application [8].

Here’s a breakdown of my [code](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/fastqc.sh) that I used for Fast QC:

`fastqc -t 4 \`
`-o $OUTPUT \`
`-d $OUTPUT \`
`$INPUT`

`fastqc: This command invokes the FastQC software for quality control analysis of sequencing data.`

`-t: specifies the number of threads or CPU cores to be used for parallel processing, which here we used 4 threads.`

 `-o: defines the output directory where the generated FastQC reports will be saved.`

`-d: specifies the data directory, which is the location where any temporary files or data generated during the analysis will be stored.`


The Fast QC outputs several different files which includes HTML files. Heres are 2 graphs for forward and reverse strain for ERR2036629 as an example of the files that I picked to analyse.

**_Forward Strand for ERR2036629_**
![](https://user-images.githubusercontent.com/65960805/239144716-7276dfb2-a511-4641-ad76-aa95f3e961b4.png)
`Figure.2.1 Forward Strand for ERR2036629`

**_Reverse Strand for ERR2036629_**
![](https://user-images.githubusercontent.com/65960805/239144714-566534f7-9f17-44dd-8eaf-d11510f5a56d.png)
`Figure.2.2 Reverse Strand for ERR2036629`

The graph shows the reads in the graph. you have the green, yellow, and red layers. It shows the reads from great quality to bad quality respectively.


## Trimmomatic:
Trimmomatic is a quick, multithreaded command line utility that may be used to trim, crop, and remove adapters from Illumina (FASTQ) data [9].

Here’s a breakdown of my [code](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/trimmomatic.sh) that I used for Trimmomatic:

`trimmomatic PE -threads 4 -phred33 \`
`$INPUT/ERR2036629_1.fastq.gz $INPUT/ERR2036629_2.fastq.gz \`
`-baseout $OUTPUT/ERR2036629_trimmed_.fastq.gz \`
`ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 \`
`LEADING:3 \`
`TRAILING:3 \`
`SLIDINGWINDOW:4:15 \`
`MINLEN:36`

`trimmomatic: This is the name of the tool or program being executed.`

`PE: option specifies that the input reads are paired-end`

`-threads: sets the number of threads or processors to be used for parallel processing.`

`-phred33: indicates that the quality scores in the input FASTQ files are encoded using the Phred+33 format.`

`-baseout: indicates what to name the output file`

`ILLUMINACLIP: This option specifies adapter trimming.`

`LEADING:3: This option removes low-quality bases from the beginning (5') of the reads if their quality falls below a threshold of 3.`

`TRAILING:3: This option removes low-quality bases from the end (3') of the reads if their quality falls below a threshold of 3.`

`SLIDINGWINDOW:4:15: This option performs sliding window trimming, where a sliding window of 4 bases moves along the read, and if the average quality within the window falls below 15, the bases within the window are trimmed.`

`MINLEN:36: This option discards reads that become shorter than 36 bases after trimming.`

Basically from here by applying Trimmomatic, It performed various trimming and quality filtering operations on paired-end Illumina sequencing reads. This process has been repeated in total 5 times for different files and outputted in a serpent folder. Then with the new times Fast QC was applied to them to output the trimmed Fast QC results to be compared.

**_Forward Strand for ERR2036629_**
![](https://user-images.githubusercontent.com/65960805/239147359-c7359c50-f7f6-4fd7-88c2-3f5d70d1a93c.png)
`Figure.2.3 Forward trimmed Strand for ERR2036629`

**_Reverse Strand for ERR2036629_**
![](https://user-images.githubusercontent.com/65960805/239147355-ee17fe0c-4707-4a73-a481-3cd5fefb9062.png)
`Figure.2.4 Reverse trimmed Strand for ERR2036629`

By viewing and comparing the 2 figures, we can see that by removing a significant amount of adapter material during the trimming process, the readings' quality has been significantly improved. As a result, the reduced reads are accepted for use in further analytic operations.


***

# Genome Comparison
The fourth phase is genome comparison. Here we compared the strain that I got from assembly to the strain that is most similar to it which is the ML-04 genome using blast and then viewing the file in Artemis for feather analysis.

## Blast:
Blastn is part of BLAST a local alignment mechanism that enables you to compare two nucleotide sequences or a nucleotide query against a database. It can be used for the entire genome or just one gene. After that, we used the blastn technique to make pairwise alignments of each species against this database. And for our case as mentioned before we blasted our strain against the ML-04 strain [10].

Here’s the [code](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/blastn.sh) and the explanation of it:

`blastn -query $CANU -subject $ML_04 -outfmt 6 -out $OUTPUT/blastn.txt`


`blastn: executes blast tool, specifically nucleotide-nucleotide sequence comparisons.`

`-query: specifies the query sequence file or sequence to be used in the BLAST search.`

`-subject: specifies the subject sequence file or sequence against which the query sequence will be compared.`

`-outfmt: specifies the output format of the BLAST results, I’ve put 6 which is the tabular format.`

`-out: showed where the output file would be saved.`

After blasting the 2 files, the next step is to take the output file and visualise it on Artemis using the ACT program.


## Synteny:
Artemis Comparison Tool (ACT) is another visualisation tool specially designed for displaying pairwise comparisons between two or more DNA sequences (obtained with BLAST).

The figure below shows the Syntany graph that I constructed using ACT. The Synteny graph is the visual representation of gene order preservation and rearrangements in related genomes. It aids in understanding genome evolution and conservation by identifying conserved gene order, detecting rearrangements, and analysing evolutionary links [11]. Here in the figure the blue represents the Syntanys and the red represents the inversions . And from that, we can see that there are more similarities than differences here because these organisms are very closely related. Of course, there are some inversions here but it’s to be expected for some regions to be different, but overall there are more similarities than differences.

![](https://user-images.githubusercontent.com/65960805/239149369-2596c16b-6a0b-448a-b32c-551997605fa7.png)
`Figure.3 Syntany Graph`

Again I’ve compared my results to my colleagues and found again differences in the sense that it was the opposite of theirs. Similar to the MUMerplot, I've put the order of my fasta file and the ML-04 file in the opposite order of theirs hence getting the opposite Synteny than theirs.


***

# Mapping, Counting, and Deferential Expression
The last phase of the genome analysis is Mapping, Counting, and Deferential Expression. Here we want to align reads to a reference genome, taking from the DNA and RNA and mapping it. Then, after mapping RNA reads to a reference. to ascertain how many reads correspond to certain genomic characteristics, such as genes or particular contigs. This phase is crucial for determining the levels of gene expression and carrying out a differential expression analysis. And lastly, To compare gene expression between samples we use Deferential Expression to analyze the differences in gene expression between conditions or groups.

## combining HTseq with BWA and Samtools:
Here I’ve decided to combine Mapping and Counting into one step for easier and faster processing. For mapping, I used BWA, for post-mapping I used SAMtools, and for counting I used HTseq.

 BWA (Burrows-Wheeler Aligner) is a flexible software programme made primarily for mapping low-divergent sequences to a reference genome, with the exception of sequences with an exon-intron structure. Reads are often mapped to assembled genomes in a variety of lab settings to serve a variety of goals. BWA-MEM, which is suitable for sequences with a length of 70 bp to 1 MB, is the approach that we can employ [12].

 SAMtools is a potent toolbox used for post-mapping analysis on alignment files in the SAM format. It provides a variety of tools for manipulating alignments, including sorting, merging, indexing, and creating alignments in a format specific to each place. These features provide you with the ability to effectively extract certain data from mapping files and carry out a number of activities [2].

HTSeq is a Python tool created especially for this purpose, to make it easier to count mapped reads connected to genomic characteristics. A comprehensive investigation of gene expression patterns is made possible by the powerful capabilities provided by HTSeq for precisely measuring the reads that correspond to different genomic characteristics [13].

Here's a snippet and a breakdown of all the tools combined together into one [code](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/htseq.sh):

`bwa mem -t 5 $CANU $TRIMMED/ERR2036629_trimmed__1P.fastq.gz $TRIMMED/ERR2036629_trimmed__2P.fastq.gz -- samtools sort -- htseq-count -t CDS -i ID -f bam -s no -r pos - $PROKKA > $OUTPUT/output_2036629.txt`

* The BWA part is used to align the trimmed paired-end RNA reads to the reference genome with 5 threads to be used during the alignment (-t 5).

* Then the output (BAM file) will be input into SAMtools which sorts the resulting SAM (Sequence Alignment/Map) file.

* Then the sorted BAM file from the previous step is input into HTseq, which will count the number of reads aligned to each genomic feature (in this case, CDS - coding sequences). -t stands for the type which is CDS. The -I stands for the feature ID attribute to be used. -f specifies the input format which is BAM. -s stands for strand-specificity (as non-stranded). -r specifies the order of SAM/BAM records to be sorted by position.

Basically, this command aligns trimmed paired-end RNA reads to a reference genome using BWA, sorts the resulting alignment file using Samtools, and then performs read counting on specific genomic features using HTseq-count, generating an output file containing the read counts. The code would run 5 times for the 5 different trimmed files.


## DESeq2:
After the entire process is done we employ our DESeq2 (a package that we will run for Deferential Expression). DESeq2 is an R package used to analyze the differences in gene expression between conditions or groups. DESeq2 helps estimate variance-mean dependence in the read counts and performs statistical tests for detecting differential expression [2]. For this part, we will look at different plots we made by using DEseq2 in the R program and analyse them. If you want to view the R code, you can go [here](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/DESeq2.R). The three types of plots we outputted were PlotMA, Heat Map, and PCA plot.

### MA Plot
In genomics and bioinformatics, the differential expression of genes or characteristics between two conditions or experimental groups is typically visualised using the MA plot, a graphical depiction. The "A" refers to average abundance or intensity, while the "M" stands for log-ratio or log-fold change [14].

For the plot that I got, as seen below, the blue dots represent a significant value if blue is under 0.05, and the grey represents the opposite. The dotes that are above the 0 line represent the continuous group. The dotes that are under the 0 line represent the bioleaching group. If the dotes are under the line then it's more expressed in bioleaching and if over more then it's more expressed in the continuous group.

![](https://user-images.githubusercontent.com/65960805/239162570-4d976482-d640-4fbb-9d45-4d140979de0d.png)
`Figure.4.1 MA Plot`

### HeatMap
A heatmap is a type of visualisation that shows the relative values of a matrix or dataset through colour coding. In data analysis, heatmaps are often employed, especially in the domains of genetics, bioinformatics, and data visualisation [15].

Here I created the Heatmap to show how gene expression is affected by the two conditions. The heatmap highlights the top 20 genes 10 with the most significant upregulation i.e. continuous group and 10 with the most significant downregulation i.e. bioleaching group. Gene names and functions were obtained from earlier annotations (Prokka). The data were transformed using the varianceStabilizingTransformation (VST) method for better visualization. on the right side of the heatmap there are the continuous groups and on the left side is the bioleaching group. the higher the heat scale is the more expressed is one of the 2 groups. here I can see that continues and the bioleaching groups are equal and there isn't one group that is more expressed than the other. Later on, I used the heat map to compare the .tsv file from Prokka to see if there are any significant features that I can find here.

![](https://user-images.githubusercontent.com/65960805/239162662-f60eae3d-4f2d-405a-a9b4-5d2e1217d8c7.png)
`Figure.4.2 Heat Map`

### PCA Plot
A PCA plot is a way to simplify and visualize complex data. It helps us see patterns and relationships by reducing the data's dimensions while keeping the important information. Each point on the plot represents a data point, like a sample or an individual. The position of the points is determined by combining the original data in a way that captures the most significant differences. By looking at the plot, we can understand how the data points relate to each other and find groups or trends in the data. PCA plots are used in many areas, such as biology, genetics, finance, and image analysis, to gain insights from large and complex datasets [15][16].

Based on the PCA plot I got, it can be observed that a distinct separation between the two conditions, bioleaching and continuous. The data points belonging to each condition form distinct clusters, indicating a clear differentiation between the two groups.

![](https://user-images.githubusercontent.com/65960805/239162716-7ee5ddd7-59ae-4f9c-b55c-f2c65c7b4bd6.png)
`Figure.4.3 PCA Plot`

***

# Discussion and Conclusion

The assembly of the Leptospirillum ferriphilum type strain genome was successfully accomplished, aligning well with the available reference genome and evaluated. using Prokka, annotated the prokaryotic genomes and streamlined the annotation process, combined Structural and functional annotation tools, and provided valuable insights into the genetic elements within the assembled genome. Furthermore, we checked the quality of the preprocessed data before and after trimming, resulting in the trimming process has effectively enhanced the quality of the reads by eliminating a substantial amount of adapter content. We then proceeded to compare the ML-04 genome from NCBI and the genome obtained from genome assembly in ACT which shows that the synteny is seen between these two strains, which show more similarities than differences between the genes. Lastly, we mapped and sorted our gene files To facilitate the counting of mapped reads associated with genomic features using HTSeq. Then used Deferential Expression at the end to show different types of plots and applied analysis regarding the genomes using PlotMA HeatMap, and PCA plot. When comparing the findings from Deferential Expression to the paper, we could see that we had mostly similar results to the findings in the paper.

From the paper, utilizing PacBio single-molecule real-time (SMRT) long-read sequencing, researchers successfully assembled a circular chromosome and gained valuable insights into how L. ferriphilumT adapts to acidic, metal-rich environments found in sulfidic minerals. This knowledge has implications not only in natural surroundings but also in industrial applications. In addition, by sequencing RNA transcripts and identifying proteins, scientists were able to uncover the stress factors involved in chalcopyrite biomining and shed light on the resistance systems deployed by L. ferriphilumT.Further, Adaptations mentioned were: General genome data, Comparison with other Leptospirillum ferriphilum genomes, Energy conservation, Carbon dioxide fixation, Nitrogen fixation, pH homeostasis mechanisms, Metal resistance systems, Oxidative stress management, Chemotaxis and motility, Quorum sensing and c-di-GMP, Biofilm formation, and Biomining lifestyle [1].

when comparing the genes from the Heatmap and looking in the Prokka .tvs file, these are some noticeable finds:
1. _more expressed in continuous:-_
* LAMINCKD_00196 -- Adenylylsulfate reductase subunit beta -- Energy conservation
* LAMINCKD_00197 -- Adenylylsulfate reductase subunit alpha -- Oxidative stress management
* LAMINCKD_00273 -- Diaminobutyrate--2-oxoglutarate transaminase -- Nitrogen fixation
* LAMINCKD_00274 -- L-ectoine synthase -- Oxidative stress management
* LAMINCKD_01758 -- Sulfite reductase [ferredoxin]-- Nitrogen fixation
2. _more expressed in Bioleaching:-_
* LAMINCKD_00406 -- Flagellum site-determining protein YlxH -- Chemotaxis and motility
* LAMINCKD_00407 -- Flagellar biosynthesis protein FlhF -- Chemotaxis and motility
* LAMINCKD_00408 -- Flagellar biosynthesis protein FlhA -- Chemotaxis and motility
* LAMINCKD_01845 -- Cbb3-type cytochrome c oxidase subunit CcoN1 -- Oxidative stress management

These are the results of the Heatmap and finding each gene function in the .tvs file, then finding the adapter that fits the most with the function. Some of the genes weren't mentioned because some functions didn't have an adapter that suited it or it would say hypothetical protein. 

When comparing the finding to the graph from the paper we can see that Chemotaxis and motility are more expressed in bioleaching in both my findings and the papers because it allows more efficient colonization to mineral surfaces than others. Also, the paper and the analysis agree that the Oxidative stress management is more represented in the continuous group than in bioleaching.

In addition to this I decided to look at the heatmap with the raw .tvs file and I found the only other gene that wasn't mentioned and its the LAMINCKD_02318 gene in bioleaching group. this gene coralets the most to the Metal resistance systems. This adapter only occurred in the bioleaching for me and it was more expressed in bioleaching in the paper. As mentioned in the paper the metal resistance gene is made up mostly of copper efflux systems which containis chalcopyrite (CuFeS2) [1].

![](https://user-images.githubusercontent.com/36506640/239095152-9cd425c7-c853-4284-8d1d-db5cb77964b9.png)
`Figure.5 Overview of differential expression in the paper`

overall, for the most part, my results and the paper's findings do have similar conclusions. I feel like in general the paper and the analysis agree that bioleaching cultures and the continuous group seem to have an equal expression in general. some adaptations are more expressed in the bioleaching group and some more in the continuous group. similarly when looking at the heat map analysis, where both groups are equally expressed but when looking at the genes from the heatmap in Prokka .tvs some adapters are more expressed in one group than the other and vice versa.


***

# References 
[1] https://journals.asm.org/doi/10.1128/aem.02091-17

[2] Genome analysis Student Manual 2023.pdf

[3] https://canu.readthedocs.io/en/latest/quick-start.html

[4] https://quast.sourceforge.net/docs/manual.html

[5] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2694472/

[6] https://mummer.sourceforge.net/manual/#mummerplot

[7] https://academic.oup.com/bioinformatics/article/30/14/2068/2390517

[8] https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

[9] http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf

[10] https://www.ncbi.nlm.nih.gov/books/NBK569839/

[11] https://academic.oup.com/bioinformatics/article/21/16/3422/216339?login=false

[12] https://bio-bwa.sourceforge.net/bwa.shtml

[13] https://htseq.readthedocs.io/en/release_0.9.1/count.html#count

[14] https://hemtools.readthedocs.io/en/latest/content/Bioinformatics_Core_Competencies/MA-plot.html

[15] https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf

[16] https://www.sartorius.com/en/knowledge/science-snippets/what-is-principal-component-analysis-pca-and-how-it-is-used-507186