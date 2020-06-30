The **Add columns** [[HXL filter|Filters]] expands a dataset with new columns, adding the same fixed value in every row.

For example, if you collect a 500-row dataset where every row applies to Kenya, you probably won't add a ``#country`` column and type "Kenya" in 500 times under it; however, when you exchange that dataset with others, they may need that information, since they may be working with datasets from several countries.  Other fixed values &mdash; like the date or the reporting organisation &mdash; are also good candidates for this filter.

## Options

The filter takes one or more _new-columns specifications._  The specification can be as simple as a regular HXL tag spec (with or without the leading ``#``) followed by ``=`` and a value, like ``#org+reporting=CRS`` or ``date=2015-10-01``.  You can also include a new text header by placing it before the ``#``; for example, this specification adds the tag ``#country`` and the text header "Country name": ``Country name#country=Kenya``

The filter also allows you to specify whether new columns should appear after existing columns (the default) or before them.

## Example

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

### Command line

On the command line, use the _hxladd_ program (``hxladd -h`` for help):

```
hxladd -b -s 'date=2015-03-31'
```

### Python

In a Python script, use the _[add_columns](http://hxlstandard.github.io/libhxl-python/hxl.model.Dataset-class.html#add_columns)_ method:

```
hxl.data(url).add_columns('date=2015-03-31', before=True)
```

You can also include a list of new-column specifications:

```
hxl.data(url).add_columns(['date=2015-03-31', 'country=Kenya'], before=True)
```

### JSON filter properties

To create an **add columns filter** in a [[JSON spec|JSON specs]], use the following properties:

Property | Required? | Value
-- | -- | --
filter | yes | always "add_columns"
specs | yes | list of new-column specs (see above)
before | no | boolean

Example:

```
{
    "filter": "add_columns",
    "specs":  ["#country+name=Uganda", "#country+code=UGA"],
    "before": true
}
```
