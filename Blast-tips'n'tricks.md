# Blast tips'n'tricks

##### Select the best hit of a blast output.
Sometimes, the option `-max_target_seqs 1` won't give you just one subject per query, as your query may align in two or more chunks of the subject, giving you more than one output line per query. This is expected, but if you want to get the best hit only you have to filter out the results:  

```bash
sort -k1,1 -k11,11g your_blast_output | sort -u -k1,1 --merge > your_best_hit_output
```

Notice that this works only in the default `-outfmt`, where the e-value is in the 11th column (see here the logic of `-k11,11g` and take a look to `man sort` for more information on the command). If you are using a custom `-outfmt` point change `-k11,11g` to the n-th column where your e-value is. You can sort by bitscore if you wish, or combine both sorting methods. Remember that you want the smaller e-value and the larger bitscore, so your sort instance should include the suffix `r` as in `-k12,12gr`.  

