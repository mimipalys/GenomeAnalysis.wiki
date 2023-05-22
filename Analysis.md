# `Welcome to the GenomeAnalysis Analysis page :)`

***

## **Project Plan**

the structure of the analysis mainly followed the [Flow Chart](https://github.com/mimipalys/GenomeAnalysis/wiki/Project-Wiki#flow-chart) from the project plan. I decided my work into 4 main categories which I followed respectively: Assembly (blue), Illumina (yellow), Sequencing (red), Aligner (green).

I also stored my Analysis results from running the scripts into 2 main section: Genome Assembly, which includes genome assembly, evaluation, annotation, and comparison; and differential expression, which includes quality control, trimmed reads, quality plots, read counts.

***
## **Assembly**
### Canu:
Canu is a de novo whole-genome shotgun (WGS) assembler especially designed for long-read sequencing technologies.

The genomic DNA of the Leptospirillum ferriphilum type strain was sequenced using two PacBio SMRT cells, resulting in raw long read data. We selected the Canu assembler for this analysis due to its ability to perform quality checks and incorporate a trimming step. To initiate the assembly process, we directly utilized the raw reads with the following [command](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/canu.sh), which triggers the Canu pipeline encompassing three phases: correction, trimming, and assembly. The outputs from each step were retained.

the command brakes down into the following:

-p: The -p flag is used to specify the prefix or name of the assembly project. In this case, it is set to "lferriphilum".

-d: The -d flag is used to specify the output directory where the Canu assembly results will be stored. You should replace "$OUTPUT" with the desired path to your output directory.

genomeSize=estimated_size: This option is used to provide an estimate of the genome size to Canu. Replace "estimated_size" with the estimated size of the Leptospirillum ferriphilum genome (I put 2.4m).

-pacbio: This option indicates that the input data is raw PacBio long reads in FASTQ format (aka $INPUT).


## **Evaluation**
Once the assembly process is completed, it is crucial to evaluate the quality of the assembly to determine if any further reassembly or rechecking is necessary. To accomplish this, several software tools were employed. Initially, QUAST and MUMmerplot were utilized for this purpose. These tools provide comprehensive assessments of assembly quality, including metrics such as contig length, N50, and alignment comparisons.

#### Quast:
QUAST evaluates how good a newly generated genome assembly is. It can work both with and without a reference genome to compare with, and accepts multiple assemblies.click [here](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/quast.sh) to view the command used for Quast. quast.py: This command invokes the QUAST software for performing the evaluation. -R $REF: This option specifies the reference genome file ($REF) to be used for comparison during the evaluation. QUAST will align the assembly against the reference genome for analysis. -o $OUTPUT: This option specifies the output directory ($OUTPUT) where the QUAST evaluation results will be saved. QUAST will generate various files and reports in this directory. --gene-finding: This option enables gene finding during the QUAST analysis. It instructs QUAST to predict genes in the assembly and compare them with the reference genome.

The quast.py will output report.pdf which can be easily interpreted. Couple plots obtained through such file are below:

_**The cumulative length plot**_ demonstrates the similarity in kilobase pairs (kbp) between the contigs obtained from the Canu genome assembly and the reference genome. The plot indicates that the cumulative length of the contigs closely matches that of the reference genome. This similarity implies that the assembly is of high quality, as there are no significant differences in the overall length of the contigs. Therefore, we can conclude that the assembly obtained from Canu is robust and reliable.

<img width="754" alt="Screenshot 2023-05-18 at 6 05 36 AM" src="https://github.com/mimipalys/GenomeAnalysis/assets/65960805/76d351b7-48ba-4da8-b48a-bc9d97ff48a6">

_**The GC content plot**_ reveals a striking similarity in the GC contents between the reference genome and our assembled genome. This close resemblance strongly suggests that the assembly is of high quality. The nearly identical GC contents further support the notion that the assembly we obtained is accurate and reliable.

<img width="754" alt="Screenshot 2023-05-18 at 6 10 58 AM" src="https://github.com/mimipalys/GenomeAnalysis/assets/65960805/c0bdb2fe-946a-4f2f-a2d5-e13f4bb16cc4">

#### MUMmerplot:

MUMmerplot is a tool that utilizes the output from mummer, nucmer, or promer (which perform whole-genome alignments) to generate alignment dot-plots. These dot-plots provide a visual comparison of the similarities between two aligned assemblies.

Here are a few additional notes regarding MUMmerplot usage:

When working with datasets that include multiple contigs, it is recommended to use the parameters -R and -Q. These parameters help in distinguishing and delineating the different contigs, making the plot interpretation easier.
In cases where the assembly consists of numerous contigs, it may be necessary to remove the smaller contigs or concatenate them to improve the readability of the dot-plot.
By leveraging MUMmerplot, you can generate informative dot-plots that allow for the visual inspection of aligned assemblies, facilitating the identification of similarities and differences between the sequences.
click [here](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/mumerplot.sh) to view the command used for Quast. 
Let's break down the code for the mummerplot command and the subsequent gnuplot command:
1. `mummerplot`: This command invokes the `mummerplot` tool, which is part of the MUMmer suite, for generating alignment dot-plots.

2. `-Q $INPUT`: The `-Q` flag specifies the query input file for the alignment. Here, `$INPUT` refers to the path or file name of the query input, typically an assembled genome or contigs file.

3. `-R $REF`: The `-R` flag specifies the reference input file for the alignment. `$REF` represents the path or file name of the reference input, typically a reference genome or contigs file.

4. `$OUTPUT/lferriphilum.mums`: This parameter represents the path to the MUMs file generated by a previous MUMmer alignment (e.g., `nucmer` or `promer`). The MUMs file contains the alignment information necessary for plotting.

5. `--png --prefix=lferriphilum`: These options specify the output format (`--png`) as a PNG image file and set the output prefix to "lferriphilum". Adjust the prefix as desired.

Once the `mummerplot` command is executed, it will generate the dot-plot image file (e.g., `lferriphilum.png`).

6. `gnuplot lferriphilum.gp`: This command invokes `gnuplot` to generate the dot-plot image using a Gnuplot script file (e.g., `lferriphilum.gp`) generated by `mummerplot`. Gnuplot is responsible for rendering and generating the final dot-plot image based on the provided data.

By running these commands, you will obtain a dot-plot image (in PNG format) that represents the alignment and similarities between the query genome assembly (`$INPUT`) and the reference genome (`$REF`), based on the MUMs file (`$OUTPUT/lferriphilum.mums`).

![lferriphilum](https://github.com/mimipalys/GenomeAnalysis/assets/65960805/554be8b1-0b74-468f-a5c6-9c917a655908)

The plot displays two contigs from the reference genome on the x-axis and two contigs from the genome assembly on the y-axis. Contig 1 from the assembly aligns well and connects fully with the reference, but its unsorted order creates a "leap" in the plot despite the similarities. The lengths of contig 1 differ between the paper and the assembly report, explaining the small representation of contig 2 in the plot due to its shorter length.

## **Annotation**
### Prokka:

The final step in the DNA assembly process involves annotation using Prokka. After assembling our genome, the next task is to predict the genetic elements it contains. To enhance our annotation, it is valuable to associate biological information with the predicted genetic elements, such as their biochemical functions or involvement in specific biological processes. An effective approach is to utilize software pipelines that automate the annotation process by combining multiple programs.

However, it's important to note that while these automated approaches provide a solid starting point, they may contain errors and often require manual curation for thorough analysis.

Prokka is a software pipeline specifically designed for the annotation of prokaryotic genomes. It incorporates various tools to perform both structural and functional annotation, enabling the prediction and identification of genetic elements encoded in the genome.

By utilizing Prokka, we can streamline the annotation process, combining structural and functional annotation tools, and provide valuable insights into the genetic elements within the assembled genome.

the following command is used to run Prokka:

```bash
prokka --outdir $OUTPUT --prefix prokka_combined $INPUT
```

Explanation:

- `prokka`: This command invokes the Prokka software for genome annotation.

- `--outdir $OUTPUT`: The `--outdir` option specifies the output directory where the annotation results will be saved. `$OUTPUT` represents the path or directory name where you want to store the output files.

- `--prefix prokka_combined`: The `--prefix` option sets the prefix for the output files. In this case, the prefix is set as "prokka_combined". The output files will have this prefix followed by specific extensions denoting their contents.

- `$INPUT`: This parameter represents the input file containing the assembled prokaryotic genome that you want to annotate. It could be a FASTA file containing the genomic sequence.

When you execute this command, Prokka will perform annotation on the provided input genome, and the annotation results will be saved in the specified output directory (`$OUTPUT`). The output files will have the prefix "prokka_combined" followed by extensions indicating their respective contents (e.g., `.gbk` for the annotated genome in GenBank format).

***
## **Pre Processing and Quality control Reads**
Before proceeding with any analysis involving sequencing reads, it is important to perform reads quality control. It is not advisable to use the raw data directly, as some reads may have suboptimal quality, potentially leading to errors or artifacts in subsequent analyses. Therefore, the initial and essential step when working with reads is to evaluate the quality of the data.

If the quality assessment reveals inadequacies in the data, such as regions with low quality or lingering adapters, it is recommended to remove those problematic parts from the reads. Subsequently, it is crucial to reassess the quality of the data to ensure that all issues have been effectively addressed and resolved.

By performing thorough reads quality control, you can mitigate potential errors and artifacts, ensuring the reliability of your subsequent analyses.

### Fast QC:
FastQC is a tool specifically designed to assess the quality of short reads obtained from high-throughput sequencing pipelines. Its main objective is to offer a straightforward and user-friendly approach for quality checking. FastQC achieves this by employing a modular analysis framework that generates a comprehensive report. This report provides a quick overview, allowing you to swiftly identify any potential issues or problems present in your data. By utilizing FastQC, you can gain valuable insights into the quality of your sequencing reads, enabling you to make informed decisions and address any concerns before proceeding with subsequent analyses. we used Fast QC in 2 ways, one before trimming the data and one after.

The provided command demonstrates the usage of FastQC to perform quality control analysis on sequencing data. Let's break down the command:

```bash
fastqc -t 4 \
-o $OUTPUT \
-d $OUTPUT \
$INPUT
```

- `fastqc`: This command invokes the FastQC software for quality control analysis of sequencing data.

- `-t 4`: The `-t` option specifies the number of threads or CPU cores to be used for parallel processing. In this case, `4` indicates that FastQC will utilize four threads to expedite the analysis if multiple CPU cores are available.

- `-o $OUTPUT`: The `-o` option defines the output directory where the generated FastQC reports will be saved. `$OUTPUT` represents the path or directory name where you want to store the output files.

- `-d $OUTPUT`: The `-d` option specifies the data directory, which is the location where any temporary files or data generated during the analysis will be stored. Again, `$OUTPUT` denotes the path or directory name you have chosen for this purpose.

- `$INPUT`: This parameter represents the input file(s) or data that you want to analyze using FastQC. It can be one or multiple files, typically in FASTQ format, containing the sequencing reads.

The following plots were obtained using FastQC:

### Forward Strand for ERR2036629
![forward](https://github.com/mimipalys/GenomeAnalysis/assets/65960805/7276dfb2-a511-4641-ad76-aa95f3e961b4)

### Reverse Strand for ERR2036629
![reverse](https://github.com/mimipalys/GenomeAnalysis/assets/65960805/566534f7-9f17-44dd-8eaf-d11510f5a56d)

The output of FastQC contains result in HTML format. To collate the results, MultiQC is used. MultiQC combines the plot to a single plot.

### Trimmomatic:
When working with short-read data, it is crucial to eliminate low-quality base-calls and remove any adapters present in the reads. While some assemblers may handle this step automatically, there are cases where manual intervention is necessary and cannot be avoided. This process can be time-consuming and consume a significant amount of storage space. Therefore, we provide pre-trimmed reads to save you time and storage resources. However, for certain samples, you may still need to perform trimming.

Trimmomatic is a powerful and efficient command-line tool designed for trimming and cropping Illumina (FASTQ) data, as well as removing adapters. Adapters can be problematic depending on the library preparation and intended downstream applications. Trimmomatic offers fast, multi-threaded capabilities, making it a valuable tool in the preprocessing of sequencing data to ensure high-quality and adapter-free reads for subsequent analyses.you can view the trimmomatic code by clicking [here](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/trimmomatic.sh)

After trimming the reads FastQC is run again, this time with the trimmed reads. these are the resulting plots from trimmed FatQC:

### Forward Strand for ERR2036629
![trimmedforward](https://github.com/mimipalys/GenomeAnalysis/assets/65960805/c7359c50-f7f6-4fd7-88c2-3f5d70d1a93c)

### Reverse Strand for ERR2036629
![trimmed reverse](https://github.com/mimipalys/GenomeAnalysis/assets/65960805/ee17fe0c-4707-4a73-a481-3cd5fefb9062)

The graph illustrates the presence of adapters in the trimmed reads. It indicates that a significant portion of the adapters has been successfully removed, resulting in only a few remaining sequences. These remaining sequences can be considered negligible in the context of further analysis.

The results demonstrate that the trimming process has effectively enhanced the quality of the reads by eliminating a substantial amount of adapter content. Consequently, the trimmed reads are deemed suitable for subsequent analysis tasks.


***
## **Synteny Genome Comparison**
We conducted a synteny comparison to assess the conservation of homologous genes and their order across different species in relation to the L. ferriphilum type strain. By examining the ML-04 gene and my gene, we aimed to gain insights into the degree of gene conservation and the preservation of gene order across species, particularly in relation to the L. ferriphilum type strain.

### Blastn:
To generate the synteny plots, we first created a BLAST database using the sequence of the L. ferriphilum type strain. Blastn is a local alignment algorithm included in BLAST that allows you to compare a nucleotide query against a database, or two nucleotide sequences against each other. It can be used from a single gene to the entire genome. Subsequently, we performed pairwise alignments of each species against this database using the blastn algorithm. The code snippet provided below demonstrates the construction of the database and the comparison with L. ferriphilum ML04. Similar code was utilized for the remaining species. click [here](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/blastn.sh) to view the Blastn code.

after that I took the file ran it in artemis and run ACT on a software and this is what I got:

### Synteny graph using Aretemis
<img width="1034" alt="Screenshot 2023-05-10 at 4 30 31 PM" src="https://github.com/mimipalys/GenomeAnalysis/assets/65960805/2596c16b-6a0b-448a-b32c-551997605fa7">


The analysis shows that the genes are matching more with the reverse strand (blue)then the synteny stand (red) with some breaks in synteny that are seen as blank spaces of the L. ferriphilum ML04. Which shows that the synteny is seen between these two strain.


***
## **Mapping, Counting, and Deferential Expression**
### combining HTseq with BWA and samtools:

Aligning reads to a reference genome is a common task used for purposes such as assessing read coverage, refining assemblies, or investigating differential gene expression, among others. However, it's essential to consider the organism type when selecting appropriate software for this task.When working with read alignment, the choice of software depends on the nature of the organism. BWA (Burrows-Wheeler Aligner) is a versatile package specifically designed for mapping low-divergent sequences to a reference genome, excluding those with an exon-intron structure. It is extensively employed in various laboratory settings to map reads against assembled genomes, catering to diverse objectives.

SAMtools is a powerful toolset for performing post-mapping analyses on alignment files in the SAM format. It offers a range of utilities that enable manipulation of alignments, such as sorting, merging, indexing, and generating alignments in a per-position format. These functionalities allow you to extract specific information and perform various operations on mapping files efficiently.


Once RNA reads have been mapped to a reference genome, it becomes crucial to determine the read count mapping to different genomic features, such as genes or specific contigs. This step is essential for examining gene expression levels and conducting differential expression analysis. To facilitate the counting of mapped reads associated with genomic features, we will employ HTSeq, a Python package specifically designed for this purpose. HTSeq offers robust functionality for accurately quantifying the reads that align to various genomic features, enabling comprehensive analysis of gene expression patterns.

to view the code that has all the methods combined click [here](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/htseq.sh)

The given snippet of the command performs the following steps:

`bwa mem -t 5 $CANU $TRIMMED/ERR2036629_trimmed__1P.fastq.gz $TRIMMED/ERR2036629_trimmed__2P.fastq.gz | samtools sort | htseq-count -t CDS -i ID -f bam -s no -r pos - $PROKKA > $OUTPUT/output_2036629.txt`

1. `bwa index $CANU`: This command indexes the reference genome file specified by the variable `$CANU` using BWA (Burrows-Wheeler Aligner), creating an index file required for subsequent mapping.

2. `bwa mem -t 5 $CANU $TRIMMED/ERR2036629_trimmed__1P.fastq.gz $TRIMMED/ERR2036629_trimmed__2P.fastq.gz`: This command uses BWA to align the trimmed paired-end RNA reads (`ERR2036629_trimmed__1P.fastq.gz` and `ERR2036629_trimmed__2P.fastq.gz`) to the indexed reference genome (`$CANU`). The `-t 5` option specifies the number of threads to use during the alignment.

3. `| samtools sort`: The output from the previous command is piped (`|`) to `samtools sort`, which sorts the resulting SAM (Sequence Alignment/Map) file.

4. `| htseq-count -t CDS -i ID -f bam -s no -r pos - $PROKKA > $OUTPUT/output_2036629.txt`: The sorted BAM file from the previous step is piped (`|`) to `htseq-count`, which counts the number of reads aligned to each genomic feature (in this case, CDS - coding sequences). The `-t CDS` option specifies the feature type, `-i ID` specifies the feature ID attribute to be used, `-f bam` specifies the input file format, `-s no` specifies the strand-specificity as non-stranded, `-r pos` specifies the order of SAM/BAM records to be sorted by position, and `$PROKKA` is the annotation file. The resulting read counts are redirected (`>`) to the file `$OUTPUT/output_2036629.txt`.

this command aligns trimmed paired-end RNA reads to a reference genome using BWA, sorts the resulting alignment file using samtools, and then performs read counting on specific genomic features using htseq-count, generating an output file containing the read counts.the code would run 5 times for the 5 different trimmed files.

### DESeq2:
To compare gene expression between samples, we first count the number of reads that map to each gene. Then, we use DESeq2, an R package, to analyze the differences in gene expression between conditions or groups. DESeq2 helps estimate variance-mean dependence in the read counts and performs statistical tests for detecting differential expression.

when running [DESeq2](https://github.com/mimipalys/GenomeAnalysis/blob/main/code/DESeq2.R) in R and inputed the proper information to run the proper analyses we found the following:

### PlotMA
In this plot, the blue dots represent significant log fold change values with a p-value greater than 0.05. The plot displays the log2 fold changes relative to the mean of normalized counts for all samples in the DESeqDataSet. Values below the 0 axis indicate downregulation, while values above the 0 axis indicate upregulation. In this case, there were 363 downregulated genes and 368 upregulated genes, irrespective of their respective p-values.

<img width="596" alt="Screenshot 2023-05-18 at 12 40 43 AM" src="https://github.com/mimipalys/GenomeAnalysis/assets/65960805/4d976482-d640-4fbb-9d45-4d140979de0d">

### HeatMap
A heatmap was created to show how gene expression is affected by the two conditions. The heatmap highlights the top 10 genes with the most significant upregulation and the top 10 genes with the most significant downregulation. Gene names and functions were obtained from earlier annotations (prokka). The data was transformed using the varianceStabilizingTransformation (VST) method for better visualization.

<img width="596" alt="Screenshot 2023-05-18 at 12 40 50 AM" src="https://github.com/mimipalys/GenomeAnalysis/assets/65960805/f60eae3d-4f2d-405a-a9b4-5d2e1217d8c7">

### plotPCA
A PCA plot is a way to simplify and visualize complex data. It helps us see patterns and relationships by reducing the data's dimensions while keeping the important information. Each point on the plot represents a data point, like a sample or an individual. The position of the points is determined by combining the original data in a way that captures the most significant differences. By looking at the plot, we can understand how the data points relate to each other and find groups or trends in the data. PCA plots are used in many areas, such as biology, genetics, finance, and image analysis, to gain insights from large and complex datasets.

Based on the PCA plot, we can observe a distinct separation between the two conditions, bioleaching and continuous. The data points belonging to each condition form distinct clusters, indicating a clear differentiation between the two groups.

<img width="596" alt="Screenshot 2023-05-18 at 12 40 57 AM" src="https://github.com/mimipalys/GenomeAnalysis/assets/65960805/7ee5ddd7-59ae-4f9c-b55c-f2c65c7b4bd6">

***
## **conclusion**
The assembly of the Leptospirillum ferriphilum type strain genome was successfully accomplished, aligning well with the available reference genome and evaluated. which Prokka we annotated the prokaryotic genomes and streamlined the annotation process, combined Structural and functional annotation tools, and provided valuable insights into the genetic elements within the assembled genome. Furthermore we checked the quality of the preprocessed data before and after trimming, resulting in that the trimming process has effectively enhanced the quality of the reads by eliminating a substantial amount of adapter content. We then proceeded to compare the ML-04 gene from NCBI and gene obtained from genome assembly in ACT which shows that the synteny is seen between these two strain. Lastly, we mapped and sorted our gene files To facilitate the counting of mapped reads associated with genomic features using HTSeq. Then used Deferential Expression at the end to show different types of plot and applying analysis regarding the genes using PlotMA HeatMap,and PCA plot.

From the paper, utilizing PacBio single-molecule real-time (SMRT) long-read sequencing, researchers successfully assembled a circular chromosome and gained valuable insights into how L. ferriphilumT adapts to acidic, metal-rich environments found in sulfidic minerals. This knowledge has implications not only in natural surroundings but also in industrial applications. In addition, by sequencing RNA transcripts and identifying proteins, scientists were able to uncover the stress factors involved in chalcopyrite biomining and shed light on the resistance systems deployed by L. ferriphilumT.Further, Adaptations mentioned were: General genome data, Comparison with other Leptospirillum ferriphilum genomes, Energy conservation, Carbon dioxide fixation, Nitrogen fixation, pH homeostasis mechanisms, Metal resistance systems, Oxidative stress management, Chemotaxis and motility, Quorum sensing and c-di-GMP, Biofilm formation, and Biomining lifestyle.

when analysing the .tsv file from Prokka these are some noticeable finds:
Continues:-
LAMINCKD_00196 | Adenylylsulfate reductase subunit beta | Energy conservation

LAMINCKD_00197 | Adenylylsulfate reductase subunit alpha | Oxidative stress management

LAMINCKD_00273 | Diaminobutyrate--2-oxoglutarate transaminase | Nitrogen fixation

LAMINCKD_00274 | L-ectoine synthase | Oxidative stress management

LAMINCKD_00406 | Flagellum site-determining protein YlxH | Chemotaxis and motility

LAMINCKD_01758 | Sulfite reductase [ferredoxin]| Nitrogen fixation


Bleaching:-
LAMINCKD_00407 | Flagellar biosynthesis protein FlhF | Chemotaxis and motility

LAMINCKD_00408 | Flagellar biosynthesis protein FlhA | Chemotaxis and motility

LAMINCKD_01845 | Cbb3-type cytochrome c oxidase subunit CcoN1 | Energy conservation


























 

overall, both the paper and current results showed higher expression in metal resistance and motility related genes in bioleaching samples than continuous samples.
