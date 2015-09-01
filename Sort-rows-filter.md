The **Sort rows** [[HXL filter|Filters]] reorders the rows in a HXL dataset, into ascending or descending order, based on all columns or specific ones that you select.  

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

### From the command line

Use the _hxlsort_ program (``hxlsort -h`` for help):

```
hxlsort --tags sector dataset-in.csv
```

### In a Python program

Use the _[sort](http://hxlstandard.github.io/libhxl-python/hxl.model.Dataset-class.html#sort)_ filter method:

```
hxl.data(url).sort()
```

You can supply a single tag or a list of tags:

```
hxl.data(url).sort('sector')
```

```
hxl.data(url).sort(['sector', 'org'])
```

### In the HXL Proxy

In the [HXL Proxy](http://proxy.hxlstandard.org), choose the "Sort rows" filter type.  You can (optionally) enter a comma-separate list of column tags for sorting, and flag for reverse sort order.

![Sort rows dialog from HXL Proxy.](http://www.clipular.com/c/5110206265556992.png?k=RJjSh_UEJDkvBCTInDcNxncAsp0)
