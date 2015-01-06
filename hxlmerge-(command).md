The **hxlmerge** [[command-line tool|command-line tools]] creates a new HXL dataset that combines two other datasets. It starts with a _primary_ dataset, then adds fields from another based on shared keys.  For example, you could extract the #adm1 field from a second dataset listing administrative subdivisions, and add it the a 3W dataset, based on a shared #adm1_id (e.g. a p-code).

Along with [[hxlcount (command)]], this is one of the most difficult of the tools to learn, but also one of the most powerful, because it lets you create something entirely new.

## Usage

```
usage: hxlmerge [-h] -m filename -k tag,tag... -t tag,tag...
                [infile] [outfile]

Merge part of one HXL dataset into another.

positional arguments:
  infile                HXL file to read (if omitted, use standard input).
  outfile               HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help            show this help message and exit
  -m filename, --merge filename
                        HXL file to write (if omitted, use standard output).
  -k tag,tag..., --keys tag,tag...
                        HXL tag(s) to use as a shared key.
  -t tag,tag..., --tags tag,tag...
                        Comma-separated list of column tags to include from
                        the merge dataset.
```
