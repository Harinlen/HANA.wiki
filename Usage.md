# Command Line Arguments

## Extract

Extract the useful information from FASTA and BAM files. We expect it generates two files:

 - `.hmr_nodes` describes the contig length and restriction sites count.
 - `.hmr_reads` describes the necessary reads information (contig id, position, paired contig id, paired position).

```Bash
usage: hana_extract [-h] -f FASTA -a ALLELE -m MAPPING 1, MAPPING 2... -o OUTPUT -e ENZYME -t THREADS -r ENZYME_RANGE -q MAPQ --search-buffer SEARCH_BUF_SIZE --mapping-buffer MAP_BUF_SIZE --no-flag --no-range

  -h, --help            Show this help message and exit
  -f FASTA, --fasta FASTA
                        Contig FASTA file (.fasta/.fasta.gz)
  -a ALLELE, --allele ALLELE
                        Contig allele table file (.ctg.table)
  -m MAPPING 1, MAPPING 2..., --mapping MAPPING 1, MAPPING 2...
                        Hi-C reads mapping files (.bam/.pairs)
  -o OUTPUT, --output OUTPUT
                        Output file prefix
  -e ENZYME, --enzyme ENZYME
                        Enzyme to find in the sequence
  -t THREADS, --threads THREADS
                        Number of threads (default: 1)
  -r ENZYME_RANGE, --range ENZYME_RANGE
                        Hi-C pairs valid distance around enzyme (default: 1000)
  -q MAPQ, --mapq MAPQ  BAM minimum mapping quality (default: 40)
  --search-buffer SEARCH_BUF_SIZE
                        FASTA searching buffer size per thread (default: 32)
  --mapping-buffer MAP_BUF_SIZE
                        Mapping parse buffer size (unit: K, default: 512)
  --no-flag             Skip the flag checking
  --no-range            Skip the enzyme range checking
```

## Draft

```Base
usage: [-h] -n NDOES -r READS -a ALLELE_TABLE -o OUTPUT -b BUFFER_SIZE --min-links MIN_LINKS --min-re MIN_RE --max-link-density MAX_DENSITY
optional arguments:
  -h, --help            Show this help message and exit
  -n NDOES, --nodes NDOES
                        HMR contig node file (.hmr_nodes)
  -r READS, --reads READS
                        HMR paired-reads file (.hmr_reads)
  -a ALLELE_TABLE, --allele-table ALLELE_TABLE
                        Allele contig table (.hmr_allele_table)
  -o OUTPUT, --output OUTPUT
                        Output graph prefix
  -b BUFFER_SIZE, --buffer-size BUFFER_SIZE
                        HMR paired-reads buffer size (unit: K, default: 512)
  --min-links MIN_LINKS
                        Minimum number of links for contig pair (default: 3)
  --min-re MIN_RE       Minimum number of RE sites in a contig (default: 10)
  --max-link-density MAX_DENSITY
                        Maximum allowed link density (default: 2)
```

