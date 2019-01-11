## Manual  
### Name  
vilmas_pipeline  

### Usage  
**vilmas_pipeline** [--ref REF] [--forward FASTQ FILE] [--reverse FASTQ FILE] [--bamfile BAMFILE] [--gff GFF] [--feature FEATURE] [-t THREADS] [--snpsift] [--clean] [--done]  

### Description  
A pipeline that performs bioinformatic analysis including SNP calling, effect prediction and GFF parsing of FASTQ or BAM files.  

### Optional arguments:
```
-h/--help                 Show help message and exit.  

-f/--ref <FASTA FILE>     Reference file in FASTA format, required.  

-F/--forward <FASTQ FILE> Path to forward FASTQ file/files.   
 
-R/--reverse <FASTQ FILE> Path to reverse FASTQ file/files.  

-b/--bamfile <BAMFILE>    Path to BAM file.  

--gff <GFF FILE>          GFF file.  

--feature <FEATURE>       Feature for gff parser.  
 
-t/--threads <int>        Number of threads.  

-s/--snpsift              Run SnpSift.  
 
-r/--clean                Removes the SAM and BAM files.  

-p/--done                 Add an empty file to mark the directory as done.  
``` 
## Utility scripts  
### Name  
angsd.py  

### Usage  
**angsd.py** [--pop1 POP1] [--pop2 POP2] [--ref REFERENCE] [--window WINDOW] [--step STEP] [--clean]  

### Description  
Fst statistics using BAM file from the SAMtools step as input.  

### Optional arguments:
```
-h/--help                 Show help message and exit.

-1/--pop1 <DIRECTORY>     Path to population 1 input directory.

-2/--pop2 <DIRECTORY>     Path to population 2 input directory.

-f/--ref <FASTA FILE>     Reference file in FASTA format, required.

-w/--window <int>         Size of window.

-s/--step <int>           Size of step.

-c/--clean                Remove tmp files.
``` 
### Name  
fst.py  

### Usage  
**fst.py** [--pop1 POP1] [--pop2 POP2] [--feature] [--clean] 

### Description  
Fst statistics using VCFtools **--weir-fst-pop** takes vcf files from the SnpEff step as input.  

### Optional arguments:
```
-h/--help                 Show help message and exit.

-1/--pop1 <DIRECTORY>     Path to population 1 input directory.

-2/--pop2 <DIRECTORY>     Path to population 2 input directory.

--feature <string>        Name of GFF feature if GFF parser was used in previous step.

-c/--clean                Remove tmp files.
``` 
### Name  
make_plot.py  

### Usage  
**make_plot.py** [--inputfile INPUTFILE] [--grep CONTIGNAME]  

### Description  
Makes an interactive plot of either the ANGSD csv results or the VCFtools csv results by specifying the contig you want to plot. Outputs a html file.  

### Optional arguments:
```
-h/--help                 Show help message and exit.

-i/--inputfile <CSV>      Path to csv input file.

-g/--grep <string>        Name of contig name in quotation marks you want to plot.
``` 
