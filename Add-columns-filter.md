The **hxladd** [[command-line tool|command-line tools]] creates a new HXL dataset that adds columns with constant values before or after existing columns. 

For example, if you collect a dataset where every row applies to Kenya, you probably won't add a #country column and enter "Kenya" in every row under it; however, when you exchange that dataset with others, they may need to know the country. _hxladd_ can add the column as part of your export process to make your data more interoperable.

To use this filter in Python program, see [[hxl.filters.add (module)]].

## Usage

```
usage: hxladd [-h] -v [[Text header]#]<tag>=<value> [-b] [infile] [outfile]

Add new columns with constant values to a HXL dataset.

positional arguments:
  infile                HXL file to read (if omitted, use standard input).
  outfile               HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help            show this help message and exit
  -v [[Text header]#]<tag>=<value>, --value [[Text header]#]<tag>=<value>
                        Constant value to add to each row
  -b, --before          Add new columns before existing ones rather than after
                        them.
```

## Examples

Add the #report_date "2015-03-31" to the beginning of every row in a dataset:

```
hxladd --before --values report_date=2015-03-31 \
  <dataset-in.csv >dataset-out.csv
```

Before:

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
    <tr>
      <td>Org D</td>
      <td>WASH</td>
      <td>Coast District</td>
    </tr>
  </tbody>
</table>

After: 

<table>
  <thead>
    <tr>
      <th>#report_date</th>
      <th>#org</th>
      <th>#sector</th>
      <th>#adm1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2015-03-31</td>
      <td>Org A</td>
      <td>WASH</td>
      <td>Coast District</td>
    </tr>
    <tr>
      <td>2015-03-31</td>
      <td>Org B</td>
      <td>Health</td>
      <td>Mountain District</td>
    </tr>
    <tr>
      <td>2015-03-31</td>
      <td>Org C</td>
      <td>Education</td>
      <td>Plains District</td>
    </tr>
    <tr>
      <td>2015-03-31</td>
      <td>Org D</td>
      <td>WASH</td>
      <td>Coast District</td>
    </tr>
  </tbody>
</table>

You can also optionally include a text header to show above the new tag:

```
hxladd --before --values "Report Date#report_date=2015-03-31" \
  <dataset-in.csv >dataset-out.csv
```

<table>
  <thead>
    <tr>
      <th>Report Date</th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
    <tr>
      <th>#report_date</th>
      <th>#org</th>
      <th>#sector</th>
      <th>#adm1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2015-03-31</td>
      <td>Org A</td>
      <td>WASH</td>
      <td>Coast District</td>
    </tr>
    <tr>
      <td>2015-03-31</td>
      <td>Org B</td>
      <td>Health</td>
      <td>Mountain District</td>
    </tr>
    <tr>
      <td>2015-03-31</td>
      <td>Org C</td>
      <td>Education</td>
      <td>Plains District</td>
    </tr>
    <tr>
      <td>2015-03-31</td>
      <td>Org D</td>
      <td>WASH</td>
      <td>Coast District</td>
    </tr>
  </tbody>
</table>

