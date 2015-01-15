The **hxlvalidate** [[command-line tool|command-line tools]] uses a [[HXL schema|HXL schemas]] to look for possible errors in a dataset. You can use this tool to validate a dataset against the default core schema (which is fairly permissive), or you can create your own schema with more-specific rules for your data.

The error output is also in HXL, and you can process it further with HXL tools. By default, the output contains only the rows with errors, with tags added (#x_errors, #x_tags, #x_rows, and #x_columns) to provide additional information. If you use the <code>-a</code> (or <code>--all</code>) option, however, the output will include all of the rows from the source dataset.

This is an important quality-control tool for humanitarian data: with a custom schema, you can easily define very specific rules (e.g. the number of beneficiaries must be between 0 and 100,000, or the sector must be one of WASH|Protection|Education), and this tool can quickly find errors even in hundreds of thousands of rows of data.

## Usage

```
usage: hxlvalidate [-h] [-s schema] [-a] [infile] [outfile]

Validate a HXL dataset.

positional arguments:
  infile                HXL file to read (if omitted, use standard input).
  outfile               HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help            show this help message and exit
  -s schema, --schema schema
                        Schema file for validating the HXL dataset (if
                        omitted, use the default core schema).
  -a, --all             Include all rows in the output, including those
                        without errors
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

## Sample output

<table>
  <thead>
    <tr>
      <th>Sector/Cluster</th>
      <th>Targeted</th>
      <th>Country</th>
      <th>Error messages</th>
      <th>Error tag</th>
      <th>Error row number (source)</th>
      <th>Error column number (source)</th>
    </tr>
    <tr>
      <th>#sector</th>
      <th>#targeted_num</th>
      <th>#country</th>
      <th>#x_errors</th>
      <th>#x_tags</th>
      <th>#x_rows</th>
      <th>#x_cols</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>WASH</td>
      <td>xxx</td>
      <td>Panama</td>
      <td>Expected a number</td>
      <td>#targeted_num</td>
      <td>2</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Health</td>
      <td>1O0</td>
      <td>Colombia</td>
      <td>Expected a number</td>
      <td>#targeted_num</td>
      <td>4</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

## See also

* [[HXL schemas]]