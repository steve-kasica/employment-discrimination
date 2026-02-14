# Roundup reproduction

One thing I did to reproduct this workflow is reverse-engineer the data processed in process_eeoc.sh. To product complains for each year 10-17.

```bash
# Process 2010 data
grep "FY2010" complainst_11_17.txt > complaints_10.tsv
...
```

`complaints_17.tsv' has trouble uploading to Roundup.

# Roundup

Import `complaints_10.tsv` to `complaints_17.tsv` into a Roundup.

In Roundup stack complaints_10.tsv and complaints_11.tsv, align columns, then add the remaining years 12-17, these schemas conform to 11.

Then export.
