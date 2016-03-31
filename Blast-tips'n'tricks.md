# Blast tips'n'tricks

## Blast 101
Crash course on the usage of the `blast` suite at the biocluster. This doesn't substitute the manual at all, but it will put you up to speed with not too much reading.  

##### Creating a blast database
If you are not using any of the ready-made databases at `/gendata/databases` and you have a set of sequences you'd like to get alignments for, you should create a new database that will work with blast:

```
makeblastdb -dbtype <prot/nucl> -in <your_fasta_file> -title <nice_descriptive_string> -parse_seqids -hash_index -out <nice_descriptive_string_again> -logfile <file_name_for_logging_the_job>
```

Substitute the strings between `<>` and type `makeblastdb -help` to get more information about what you have just done.  

##### Your first blast job
Now things get serious. You have a fasta file with your queries and you want to align them to your database. You have many flavors of blast (`blastp`, `blastn`, `blastx`, `tblastn`, `tblastx`...) and they come with different algorithms and options. If you are reading this, you may want to do either a `blastn` to search for hits of a nucleotide sequence against a nucleotide database, or a `blastp` to search an amino acid sequence against an amino acid database.  

So your basic blast command will look something like

```
blastn -max_target_seqs 1 -db <path_to_your_database> -outfmt '6 qseqid sseqid pident length qstart qend sstart send evalue' -perc_identity 85 -evalue 0.1 -query <your_query_file> -out <output_file_name>
```

where you need to substitute the value of each parameter with the one you need, and the strings between `<>`. A blast against a protein database would look the same but calling `blastp` instead.  

Remember that you shouldn't run your job in the head node. Submit the job to the queue or do it interactively via `qrsh`.  

## Select the best hit of a blast output.
Sometimes, the option `-max_target_seqs 1` won't give you just one subject per query, as your query may align in two or more chunks of the subject, giving you more than one output line per query. This is expected, but if you want to get the best hit only you have to filter out the results:  

```bash
sort -k1,1 -k11,11g your_blast_output | sort -u -k1,1 --merge > your_best_hit_output
```

Notice that this works only in the default `-outfmt`, where the e-value is in the 11th column (see here the logic of `-k11,11g` and take a look to `man sort` for more information on the command). If you are using a custom `-outfmt` point change `-k11,11g` to the n-th column where your e-value is. You can sort by bitscore if you wish, or combine both sorting methods. Remember that you want the smaller e-value and the larger bitscore, so your sort instance should include the suffix `r` as in `-k12,12gr`.  
