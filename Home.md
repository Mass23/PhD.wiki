# PhD repository - Massimo Bourquin

## Chapter I - The core microbiome of the cryosphere

### 1.1 Data collection

Studies used: https://docs.google.com/spreadsheets/d/1wFrZF4SUWQxq8TH96O6XcomvVERcof0IpA99XJoZezA/edit#gid=0

> for i in $(cat accessions.txt); do fastq-dump $i --split-files --clip --readids --dumpbase --skip-technical --gzip --origfmt; done

### 1.2 Data preprocessing

preprocess_16s.py