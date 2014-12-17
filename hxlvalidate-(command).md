The **hxlvalidate** [[command-line tool|command-line tools]] uses a [[HXL schema|HXL schemas]] to look for possible errors in a dataset. You can use this tool to validate a dataset against the default core schema (which is fairly permissive), or you can create your own schema with more-specific rules for your data.

This is an important quality-control tool for humanitarian data: with a custom schema, you can easily define very specific rules (e.g. the number of beneficiaries must be between 0 and 100,000, or the sector must be one of WASH|Protection|Education), and this tool can quickly find errors even in hundreds of thousands of rows of data.

## Usage

```
Validate a HXL dataset.

positional arguments:
  infile                HXL file to read (if omitted, use standard input).
  outfile               HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help            show this help message and exit
  -s schema, --schema schema
                        Schema file for validating the HXL dataset (if
                        omitted, use the default core schema).
```

## Examples

Validate a dataset against the (permissive) core schema:

```
hxlvalidate MyData.csv
```

Validate a dataset against a custom schema:

```
hxlvalidate -s MySchema.csv MyData.csv
```

## See also

* [[HXL schemas]]