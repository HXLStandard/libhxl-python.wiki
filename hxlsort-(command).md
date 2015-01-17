The **hxlsort** [[command-line tool|command-line tools]] creates a new sorted copy of a HXL dataset, optionally using specific hashtagged columns as keys. If you do not provide a ``--tags`` (or ``-t``) option, the command will sort based on all the columns, in the order in which they appear.  There is also an option to reverse the order of sorting.

## Usage

```
usage: hxlsort [-h] [-t tag,tag...] [-r] [infile] [outfile]

Sort a HXL dataset.

positional arguments:
  infile                HXL file to read (if omitted, use standard input).
  outfile               HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help            show this help message and exit
  -t tag,tag..., --tags tag,tag...
                        Comma-separated list of tags to for columns to use as
                        sort keys.
  -r, --reverse         Flag to reverse sort order.
```

## Example

Sort a dataset using all columns:

```
hxlsort <dataset-in.csv >dataset-out.csv
```

Sort a dataset by #country first, then by #sector (when the country is the same):

```
hxlsort --tags country,sector \
  <dataset-in.csv >dataset-out.csv
```

Sort a dataset by #targeted_num in reverse order (highest first):

```
hxlsort --reverse --tags targeted_num \
  <dataset-in.csv >dataset-out.csv
```

