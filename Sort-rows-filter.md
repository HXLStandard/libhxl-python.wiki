The _Sort rows_ [[HXL filter|Filters]] reorders the rows in a HXL dataset, into ascending or descending order, based on all columns or specific ones that you select.  

* All comparisons are case- and whitespace-insensitive.
* If two values look like numbers, the will try to compare them as numbers rather than strings (so that "20" sorts before "1000" instead of after it).

## Options

* You may specify a list of tag patterns to act as sort keys, e.g. ``#adm1+name,#adm2+name``
* You may specify whether the sort should be reversed (descending order).

## Example

**Goal:** sort the dataset in ascending order by ``#sector``:

Input:

<table>
  <thead>
    <tr>
      <th>#org</th>
      <th>#sector</th>
      <th>#adm1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Org A</td>
      <td>WASH</td>
      <td>Coast District</td>
    </tr>
    <tr>
      <td>Org B</td>
      <td>Health</td>
      <td>Mountain District</td>
    </tr>
    <tr>
      <td>Org C</td>
      <td>Education</td>
      <td>Plains District</td>
    </tr>
  </tbody>
</table>

Output:

<table>
  <thead>
    <tr>
      <th>#org</th>
      <th>#sector</th>
      <th>#adm1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Org C</td>
      <td>Education</td>
      <td>Plains District</td>
    </tr>
    <tr>
      <td>Org B</td>
      <td>Health</td>
      <td>Mountain District</td>
    </tr>
    <tr>
      <td>Org A</td>
      <td>WASH</td>
      <td>Coast District</td>
    </tr>
  </tbody>
</table>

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

