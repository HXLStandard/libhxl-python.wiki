The **hxlfilter** [[command-line tool|command line tools]] creates a new copy of a HXL dataset including only the rows that match certain criteria.  You can use this tool to create (for example) a dataset containing only information for a specific geographical region, sector, beneficiary group, etc.

This command is especially useful in pipelines: you can use it to select only certain rows for other commands to act on.  If you provide multiple filters, they act as a logical OR; use _hxlfilter_ again in a pipeline to get a logical AND.

For example, to create a GeoJSON map layer of only rows related to the WASH sector, you can use a pipeline like

```
hxlfilter -f sector=WASH my-data.csv | hxl2geojson > map-layer.json
```

There are many more similar examples in the [[HXL cookbook]].

## Usage

```
usage: hxlfilter [-h] [-f tag=value] [-v] [infile] [outfile]

Filter rows in a HXL dataset.

positional arguments:
  infile                HXL file to read (if omitted, use standard input).
  outfile               HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help            show this help message and exit
  -f tag=value, --filter tag=value
                        expression for filtering (use multiple times for
                        logical OR): <hashtag><op><value>, where <op> is =,
                        !=, <, <=, >, >=, ~, or !~
  -v, --invert          Show only lines *not* matching criteria
```

Allowed operators in the comparison expression are '=', '!=', '<', '<=', '>', or '>='.

## Examples

Starting dataset:

<table>
  <tr>
    <th>Implementing organisation</th>
    <th>Cluster or sector</th>
    <th>District</th>
  </tr>
  <tr>
    <th>#org</th>
    <th>#sector</th>
    <th>#adm1</th>
  </tr>
  <tr>
    <td>Org1</td>
    <td>Health</td>
    <td>Coast</td>
  </tr>
  <tr>
    <td>Org1</td>
    <td>Education</td>
    <td>Coast</td>
  </tr>
  <tr>
    <td>Org2</td>
    <td>Health</td>
    <td>Mountains</td>
  </tr>
</table>

### Example 1: including only an #org

    hxlfilter -f org=Org1 MyData.csv

Result:

<table>
  <tr>
    <th>#org</th>
    <th>#sector</th>
    <th>#adm1</th>
  </tr>
  <tr>
    <td>Org1</td>
    <td>Health</td>
    <td>Coast</td>
  </tr>
  <tr>
    <td>Org1</td>
    <td>Education</td>
    <td>Coast</td>
  </tr>
</table>


### Example 2: excluding a #sector

    hxlfilter -v -f sector=Education MyData.csv

Result:

<table>
  <tr>
    <th>#org</th>
    <th>#sector</th>
    <th>#adm1</th>
  </tr>
  <tr>
    <td>Org1</td>
    <td>Health</td>
    <td>Coast</td>
  </tr>
  <tr>
    <td>Org2</td>
    <td>Health</td>
    <td>Mountains</td>
  </tr>
</table>

