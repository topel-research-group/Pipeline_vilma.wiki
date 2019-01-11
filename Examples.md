## Using the program  
**Input:** FASTQ files  
`vilmas_pipeline.py --ref Reference.fst --forward *R1*fastq.gz --reverse *R2*fastq.gz --clean`  
* `--ref` Reference in FASTA format  
* `--forward` Forward reads  
* `--reverse` Reverse reads  
* `--clean` Removes tmp files and SAM files

**Fst statistics:** ANGSD  
`angsd_fst.py --pop1 Pop_1/ --pop2 Pop_2/ --ref Reference.fst --window 5000 --step 1000 --clean`  
* `--pop1` Directory with individuals from population 1   
* `--pop2` Directory with individuals from population 2     
* `--ref` Reference in FASTA format    
* `--window` Window size    
* `--step` Step size   
* `--clean` Removes tmp files  
### Output:  
![screen shot 2019-01-11 at 13 24 49](https://user-images.githubusercontent.com/42669709/51033642-5cf6aa80-15a4-11e9-85d6-4f4587073f2e.png)
