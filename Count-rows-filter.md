**TODO: update to include Python and the HXL Proxy as well.**

The **hxlcount** [[command-line tool|command-line tools]] creates a new HXL dataset that is an _aggregation_ of a larger dataset: it counts how often certain combinations of values appear for the [HXL tags](http://hxlstandard.org/standard/dictionary) you specify. This command is especially useful for three purposes:

1. To generate reports (e.g. how many activities are taking place in each district for each sector).
2. To anonymise data for privacy or security (e.g. rolling up numbers to a higher administrative level).
3. To perform quality control by checking the different values for a tag (e.g. "WASH" vs "Wash" vs "Water and Sanitation" vs "Water & Sanitation").

For use within a Python application, see [[hxl.filters.count (module)]].

## Usage

```
usage: hxlcount [-h] [-t tag,tag...] [infile] [outfile]

Generate aggregate counts for a HXL dataset

positional arguments:
  infile                HXL file to read (if omitted, use standard input).
  outfile               HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help            show this help message and exit
  -t tag,tag..., --tags tag,tag...
                        Comma-separated list of column tags to include in
                        aggregated output
```

## Examples

These examples all use an actual 3W (aid activity) dataset set from [OCHA ROWCA](http://www.unocha.org/rowca/).

### Example 1: count a single field

List the organisations in a dataset along with the number of times each occurs:

```
hxlcount -t org MyData.csv
```

Result:

<table>
  <tr>
    <th>#org</th>
    <th>#x_total_num</th>
  </tr>
  <tr>
    <td>Agency for Technical Cooperation and Development</td>
    <td>12</td>
  </tr>
  <tr>
    <td>Agronomes et Vétérinaires Sans Frontières</td>
    <td>5</td>
  </tr>
  <tr>
    <td>Handicap International</td>
    <td>8</td>
  </tr>
  <tr>
    <td>International Organization for Migration</td>
    <td>35</td>
  </tr>
  <tr>
    <td>International Rescue Committee</td>
    <td>43</td>
  </tr>
  <TR>
    <TD>OXFAM</td>
    <td>3</TD>
  </TR>
  <tr>
    <td>United Nations Children's Fund</td>
    <td>5</td>
  </tr>
  <tr>
    <td>United Nations Entity for Gender Equality and the Empowerment of Women</td>
    <td>4</td>
  </tr>
  <tr>
    <td>United Nations High Commissioner for Refugees</td>
    <td>13</td>
  </tr>
  <tr>
    <td>United Nations Population Fund</td>
    <td>4</td>
  </tr>
  <tr>
    <td>World Food Programme</td>
    <td>112</td>
  </tr>
</table>

### Example 2: filter and then count

This is a more-complex example, that shows chaining the [[hxlselect|hxlselect (command)]] command together with _hxlcount_ in a pipeline, to count only _part_ of a dataset (in this case, the number of activities for each organisation working in Tombouctou, Mali).

```
hxlselect -q adm1=Tombouctou MyData.cxv | hxlcount -t org
```

Result:

<table>
  <tr>
    <th>#org</th>
    <th>#x_total_num</th>
  </tr>
  <tr>
    <td>Agronomes et Vétérinaires Sans Frontières</td>
    <td>2</td>
  </tr>
  <tr>
    <td>Handicap International</td>
    <td>8</td>
  </tr>
  <tr>
    <td>International Organization for Migration</td>
    <td>3</td>
  </tr>
  <tr>
    <td>United Nations Children's Fund</td>
    <td>1</td>
  </tr>
  <tr>
    <td>United Nations High Commissioner for Refugees</td>
    <td>3</td>
  </tr>
</table>

### Example 3: counting combinations of columns

This example counts the unique organisation/sector combinations for activities in Mali (note that an organisation appears twice if it's carrying out activities in two sectors):

```
hxlselect -q country=Mali MyData.csv | hxlcount -t org,sector
```

Result:

<table>
  <tr>
    <th>#org</th>
    <th>#sector</th>
    <th>#x_total_num</th>
  </tr>
  <tr>
    <td>Agency for Technical Cooperation and Development</td>
    <td>Water Sanitation & Hygiene</td>
    <td>12</td>
  </tr>
  <tr>
    <td>Agronomes et Vétérinaires Sans Frontières</td>
    <td>Water Sanitation & Hygiene</td>
    <td>5</td>
  </tr>
  <tr>
    <td>Handicap International</td>
    <td>Water Sanitation & Hygiene</td>
    <td>8</td>
  </tr>
  <tr>
    <td>International Organization for Migration</td>
    <td>Protection</td>
    <td>35</td>
  </tr>
  <tr>
    <td>International Rescue Committee</td>
    <td>Protection</td>
    <td>36</td>
  </tr>
  <tr>
    <td>International Rescue Committee</td>
    <td>Water Sanitation & Hygiene</td>
    <td>7</td>
  </tr>
  <tr>
    <td>OXFAM</td>
    <td>Water Sanitation & Hygiene</td>
    <td>3</td>
  </tr>
  <tr>
    <td>United Nations Children's Fund</td>
    <td>Education</td>
    <td>3</td>
  </tr>
  <tr>
    <td>United Nations Children's Fund</td>
    <td>Water Sanitation & Hygiene</td>
    <td>2</td>
  </tr>
  <tr>
    <td>United Nations Entity for Gender Equality and the Empowerment of Women</td>
    <td>Protection</td>
    <td>4</td>
  </tr>
  <tr>
    <td>United Nations High Commissioner for Refugees</td>
    <td>Protection</td>
    <td>13</td>
  </tr>
  <tr>
    <td>United Nations Population Fund</td>
    <td>Protection</td>
    <td>4</td>
  </tr>
</table>
