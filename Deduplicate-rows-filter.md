The **deduplicate rows** HXL filter removes duplicate rows from a dataset.  You can either require that all columns in a row match, or specify a list of tags that need to match to count as a duplicate (ignore other columns).

The filter will keep the _first_ matching version of each row.

## Options

The filter takes zero or more _tag patterns_ as options, specifying the columns that must match to count as a duplicate.  If omitted, all columns must match.

## Examples

### Example 1: full matches

**Goal:** remove duplicate activity reports from a dataset.  In this example, we consider two rows duplicates only if _all_ cells match.

Original dataset:

<table>
  <tr>
    <th>Registro</th>
    <th>Sector/Cluster</th>
    <th>Subsector</th>
    <th>Organización</th>
    <th>Hombres</th>
    <th>Mujeres</th>
    <th>País</th>
    <th>Departamento / Provincia / Estado</th>
    <th>Dato</th>
  </tr>
  <tr>
    <td>#record_id</td>
    <td>#sector+lang_es</td>
    <td>#subsector+lang_es</td>
    <td>#org+lang_es</td>
    <td>#targeted_num+m</td>
    <td>#targeted_num+f</td>
    <td>#country</td>
    <td>#adm1</td>
    <td>#date</td>
  </tr>
  <tr>
    <td>0001</td>
    <td>WASH</td>
    <td>XHigiene</td>
    <td>ACNUR</td>
    <td>"1</td>
    <td>100"</td>
    <td>100</td>
    <td>Panamá</td>
    <td>Los Santos</td>
    <td>2015-03-01</td>
  </tr>
  <tr>
    <td>0002</td>
    <td>Salud</td>
    <td>Vacunación</td>
    <td>OMS</td>
    <td></td>
    <td></td>
    <td>Colombia</td>
    <td>Cauca</td>
    <td></td>
  </tr>
  <tr>
    <td>0001</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>ACNUR</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>XXX</td>
  </tr>
  <tr>
    <td>0001</td>
    <td>WASH</td>
    <td>XHigiene</td>
    <td>ACNUR</td>
    <td>"1</td>
    <td>100"</td>
    <td>100</td>
    <td>Panamá</td>
    <td>Los Santos</td>
    <td>2015-03-01</td>
  </tr>
</table>

Filtered dataset:

<table>
  <tr>
    <th>Registro</th>
    <th>Sector/Cluster</th>
    <th>Subsector</th>
    <th>Organización</th>
    <th>Hombres</th>
    <th>Mujeres</th>
    <th>País</th>
    <th>Departamento / Provincia / Estado</th>
    <th>Dato</th>
  </tr>
  <tr>
    <td>#record_id</td>
    <td>#sector+lang_es</td>
    <td>#subsector+lang_es</td>
    <td>#org+lang_es</td>
    <td>#targeted_num+m</td>
    <td>#targeted_num+f</td>
    <td>#country</td>
    <td>#adm1</td>
    <td>#date</td>
  </tr>
  <tr>
    <td>0001</td>
    <td>WASH</td>
    <td>XHigiene</td>
    <td>ACNUR</td>
    <td>"1</td>
    <td>100"</td>
    <td>100</td>
    <td>Panamá</td>
    <td>Los Santos</td>
    <td>2015-03-01</td>
  </tr>
  <tr>
    <td>0002</td>
    <td>Salud</td>
    <td>Vacunación</td>
    <td>OMS</td>
    <td></td>
    <td></td>
    <td>Colombia</td>
    <td>Cauca</td>
    <td></td>
  </tr>
  <tr>
    <td>0001</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>ACNUR</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>XXX</td>
  </tr>
</table>

Note that the bottom dataset isn't filtered out, even though it has the same identifier, because some of the other cells are different.

### Example 2: partial matches

**Goal:** remove duplicate activity reports from a dataset, where duplicates are any two rows with the same identifier (even if the other cells are different).

Original dataset:

<table>
  <tr>
    <th>Registro</th>
    <th>Sector/Cluster</th>
    <th>Subsector</th>
    <th>Organización</th>
    <th>Hombres</th>
    <th>Mujeres</th>
    <th>País</th>
    <th>Departamento / Provincia / Estado</th>
    <th>Dato</th>
  </tr>
  <tr>
    <td>#record_id</td>
    <td>#sector+lang_es</td>
    <td>#subsector+lang_es</td>
    <td>#org+lang_es</td>
    <td>#targeted_num+m</td>
    <td>#targeted_num+f</td>
    <td>#country</td>
    <td>#adm1</td>
    <td>#date</td>
  </tr>
  <tr>
    <td>0001</td>
    <td>WASH</td>
    <td>XHigiene</td>
    <td>ACNUR</td>
    <td>"1</td>
    <td>100"</td>
    <td>100</td>
    <td>Panamá</td>
    <td>Los Santos</td>
    <td>2015-03-01</td>
  </tr>
  <tr>
    <td>0002</td>
    <td>Salud</td>
    <td>Vacunación</td>
    <td>OMS</td>
    <td></td>
    <td></td>
    <td>Colombia</td>
    <td>Cauca</td>
    <td></td>
  </tr>
  <tr>
    <td>0001</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>ACNUR</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>XXX</td>
    <td>XXX</td>
  </tr>
  <tr>
    <td>0001</td>
    <td>WASH</td>
    <td>XHigiene</td>
    <td>ACNUR</td>
    <td>"1</td>
    <td>100"</td>
    <td>100</td>
    <td>Panamá</td>
    <td>Los Santos</td>
    <td>2015-03-01</td>
  </tr>
</table>

Filtered dataset:

<table>
  <tr>
    <th>Registro</th>
    <th>Sector/Cluster</th>
    <th>Subsector</th>
    <th>Organización</th>
    <th>Hombres</th>
    <th>Mujeres</th>
    <th>País</th>
    <th>Departamento / Provincia / Estado</th>
    <th>Dato</th>
  </tr>
  <tr>
    <td>#record_id</td>
    <td>#sector+lang_es</td>
    <td>#subsector+lang_es</td>
    <td>#org+lang_es</td>
    <td>#targeted_num+m</td>
    <td>#targeted_num+f</td>
    <td>#country</td>
    <td>#adm1</td>
    <td>#date</td>
  </tr>
  <tr>
    <td>0001</td>
    <td>WASH</td>
    <td>XHigiene</td>
    <td>ACNUR</td>
    <td>"1</td>
    <td>100"</td>
    <td>100</td>
    <td>Panamá</td>
    <td>Los Santos</td>
    <td>2015-03-01</td>
  </tr>
  <tr>
    <td>0002</td>
    <td>Salud</td>
    <td>Vacunación</td>
    <td>OMS</td>
    <td></td>
    <td></td>
    <td>Colombia</td>
    <td>Cauca</td>
    <td></td>
  </tr>
</table>

Note that both rows with the identifier '0001' are missing this time.

## Usage

### Command line

On the command line, use the _hxldedup_ program (``hxldup -h`` for help):

```
usage: hxldedup [-h] [--sheet [number]] [--strip-tags] [-t tag,tag...]
                [infile] [outfile]

Remove duplicate rows from a HXL dataset.

positional arguments:
  infile                HXL file to read (if omitted, use standard input).
  outfile               HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help            show this help message and exit
  --sheet [number]      Select sheet from a workbook (1 is first sheet)
  --strip-tags          Strip HXL tags from the CSV output
  -t tag,tag..., --tags tag,tag...
                        Comma-separated list of column tags to use for
                        deduplication (by default, use all values).
```

### Python

In a Python script, use the _[dedup](http://hxlstandard.github.io/libhxl-python/hxl.model.Dataset-class.html#dedup)_ method:

```
source = hxl.data(url).dedup()
```

You can specify one or more tag patterns to use for deduplication:

```
source = hxl.data(url).dedup('id')
```

```
source = hxl.data(url).dedup(['org', 'sector', 'date'])
```

### HXL Proxy

In the [HXL Proxy](http://proxy.hxlstandard.org), choose the "Deduplicate rows" filter type. You can optionally enter a comma-separated list of tag patterns for row matching:

![Screenshot of deduplicate filter form in the HXL Proxy.](http://www.clipular.com/c/6596902979108864.png?k=efV98GzctQarJBEZa2hsnv8y2Zw)