**TODO: update to include Python and the HXL Proxy as well.**

The **hxlsort** [[command-line tool|command-line tools]] creates a new sorted copy of a HXL dataset, optionally using specific hashtagged columns as keys. If you do not provide a ``--tags`` (or ``-t``) option, the command will sort based on all the columns, in the order in which they appear.  There is also an option to reverse the order of sorting.

When you use the ``--tags`` (or ``-t``) option, the command applies some special sort rules based on the hashtag name:

* If the HXL hashtag ends in ``_num`` (e.g. #targeted_num) or ``_deg`` (e.g. #lat_deg), _hxlsort_ will attempt to use numeric sorting for that column, so that "80" sorts before "100".
* If the HXL hashtag ends in ``_date`` (e.g. #report_date), _hxlsort_ will attempt to use normalised date sorting for the column, so that "July 1, 2014" sorts before "31/Dec/14".
* Sorting will always be case-insensitive

For use in computer programs, see [[hxl.filters.sort (module)]].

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

