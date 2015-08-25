This [[HXL filter|Filters]] adds new columns to a dataset, with a fixed value for each row.

For example, if you collect a 500-row dataset where every row applies to Kenya, you probably won't add a ``#country`` column and type "Kenya" in 500 times under it; however, when you exchange that dataset with others, they may need that information, since they may be working with datasets from several countries.  Other fixed values &mdash; like the date or the reporting organisation &mdash; are also good candidates for this filter.

## Options

The filter takes one or more _new-columns specifications._  The specification can be as simple as a regular HXL tag spec (with or without the leading ``#``) followed by ``=`` and a value, like ``#org+reporting=CRS`` or ``date=2015-10-01``.  You can also include a new text header by placing it before the ``#``; for example, this specification adds the tag ``#country`` and the text header "Country name": ``Country name#country=Kenya``

The filter also allows you to specify whether new columns should appear after existing columns (the default) or before them.

## Examples

**Goal:** add the date "2015-03-31" to the beginning of every row in a dataset.  Use the new-column specification ``date=2015-03-31`` and set the flag to place the column before existing ones.

Original dataset:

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

Filtered dataset: 

<table>
  <thead>
    <tr>
      <th>#date</th>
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

## Usage

### From the command line

From the command line, use the _hxladd_ program (``hxladd -h`` for help):

```
hxladd -b -s 'date=2015-03-31'
```

### From a Python program

Inside a Python program, use the _[add_columns](http://hxlstandard.github.io/libhxl-python/hxl.model.Dataset-class.html#add_columns)_ method:

```
hxl.data(url).add_columns('date=2015-03-31', before=True)
```

You can also include a list of new-column specifications:

```
hxl.data(url).add_columns(['date=2015-03-31', 'country=Kenya'], before=True)
```

### From the HXL Proxy

From the [HXL Proxy](http://proxy.hxlstandard.org), choose the "Add columns" filter type.  You will enter only a single new column in each instance, with separate fields for the new tag, value, and header (and a checkbox to place the new column at the front).

![Add column dialog from HXL Proxy.](http://www.clipular.com/c/5666736182394880.png?k=TBMDYoJUPy3nFMRDcwRkylV6vOw)

