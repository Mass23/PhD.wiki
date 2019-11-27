# PhD repository - Massimo Bourquin

## Chapter I - The core microbiome of the cryosphere

### 1.1 Data collection

Studies used: https://docs.google.com/spreadsheets/d/1wFrZF4SUWQxq8TH96O6XcomvVERcof0IpA99XJoZezA/edit#gid=0

> for i in $(cat accessions.txt); do prefetch -v $i; done
> fastq-dump ... --split-files --clip --readids --dumpbase --skip-technical --gzip --origfmt

### 1.2 Data preprocessing

preprocess_16s.py

### 1.3 Taxonomy analysis

Importation of the Greengenes sequences (v.13_5):
> qiime tools import --type 'FeatureData[Sequence]' --input-path gg_13_5.fasta --output-path gg_13_5_seqs.qza

Importation of the Greengenes taxonomies (v.13_5):
> qiime tools import --type 'FeatureData[Taxonomy]' --input-format HeaderlessTSVTaxonomyFormat --input-path gg_13_5_taxonomy.txt --output-path gg_13_5_taxonomy.qza

Extraction of reads from the sequences:
> qiime feature-classifier extract-reads --i-sequences gg_13_5_seqs.qza --p-f-primer CCTACGGGNGGCWGCAG --p-r-primer GACTACHVGGGTATCTAATCC --p-min-length 250 --p-max-length 550 --o-reads gg_13_5_reads.qza

Creation of the classifier based on the reads and taxonomies                                                                              
> qiime feature-classifier fit-classifier-naive-bayes --i-reference-reads gg_13_5_reads.qza --i-reference-taxonomy gg_13_5_taxonomy.qza --o-classifier gg_13_5_341_785_classifier.qza