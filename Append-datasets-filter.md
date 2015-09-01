The **Append datasets** [[HXL filter|Filters]] extends a dataset with additional rows from one or more other datasets, so that two 500-row datasets will create a new 1,000-row dataset (not to be confused with the [[Merge columns filter]], which combines datasets side-by-side, e.g. by adding new columns).  A typical use case is combining 3W (activity) data from different clusters into a single, merged report.

* The order of columns in the result will always be the same as the columns in the first dataset (even if it is empty).
* Any additional columns that appear in subsequent datasets may be appended or ignored, depending on your requirements.

The [[Deduplicate rows]] filter can be useful after this one, if some data might appear in more than one of the source datasets.

## Options

You may specify whether to add or ignore extra columns in datasets after the first one.  Note that matching of tags and attributes is exact: ``#adm1+name`` will not be treated as identical to ``#adm1``.

## Example

First dataset:

<table>
  <thead>
    <tr>
      <th>#org</th>
      <th>#adm1</th>
      <th>#status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>UNICEF</td>
      <td>Coast</td>
      <td>IN PROGRESS</td>
    </tr>
    <tr>
      <td>Red Cross</td>
      <td>Coast</td>
      <td>IN PROGRESS</td>
    </tr>
    <tr>
      <td>WHO</td>
      <td>Mountains</td>
      <td>IN PROGRESS</td>
    </tr>
  </tbody>
</table>

Second dataset:

<table>
  <thead>
    <tr>
      <th>#adm1</th>
      <th>#status</th>
      <th>#sector</th>
      <th>#org</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Coast</td>
      <td>PLANNED</td>
      <td>Health</th>
      <td>MSF</td>
    </tr>
    <tr>
      <td>Plains</td>
      <td>COMPLETED</td>
      <td>CCCM</th>
      <td>IOM</td>
    </tr>
    <tr>
      <td>Mountains</td>
      <td>IN PROGRESS</td>
      <td>GBV</td>
      <td>WAHO</td>
    </tr>
  </tbody>
</table>

Combined _including_ extra columns from second dataset:

<table>
  <thead>
    <tr>
      <th>#org</th>
      <th>#adm1</th>
      <th>#status</th>
      <th>#sector</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>UNICEF</td>
      <td>Coast</td>
      <td>IN PROGRESS</td>
      <td></td>
    </tr>
    <tr>
      <td>Red Cross</td>
      <td>Coast</td>
      <td>IN PROGRESS</td>
      <td></td>
    </tr>
    <tr>
      <td>WHO</td>
      <td>Mountains</td>
      <td>IN PROGRESS</td>
      <td></td>
    </tr>
    <tr>
      <td>MSF</td>
      <td>Coast</td>
      <td>PLANNED</td>
      <td>Health</th>
    </tr>
    <tr>
      <td>CCCM</th>
      <td>Plains</td>
      <td>COMPLETED</td>
      <td>IOM</td>
    </tr>
    <tr>
      <td>WAHO</td>
      <td>Mountains</td>
      <td>IN PROGRESS</td>
      <td>GBV</td>
    </tr>
  </tbody>
</table>

Combined _excluding_ extra columns from second dataset:

<table>
  <thead>
    <tr>
      <th>#org</th>
      <th>#adm1</th>
      <th>#status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>UNICEF</td>
      <td>Coast</td>
      <td>IN PROGRESS</td>
    </tr>
    <tr>
      <td>Red Cross</td>
      <td>Coast</td>
      <td>IN PROGRESS</td>
    </tr>
    <tr>
      <td>WHO</td>
      <td>Mountains</td>
      <td>IN PROGRESS</td>
    </tr>
    <tr>
      <td>MSF</td>
      <td>Coast</td>
      <td>PLANNED</td>
    </tr>
    <tr>
      <td>IOM</td>
      <td>Plains</td>
      <td>COMPLETED</td>
    </tr>
    <tr>
      <td>WAHO</td>
      <td>Mountains</td>
      <td>IN PROGRESS</td>
    </tr>
  </tbody>
</table>

## Usage

### Command line

On the command line, use the _hxlappend_ program (``hxlappend -h`` for help):

```
hxlappend -x -a file2.csv -a file3.csv file1.csv
```

### Python

In a Python script, use the _[append](http://hxlstandard.github.io/libhxl-python/hxl.model.Dataset-class.html#append)_ method:

```
source = hxl.data(url).append(url2).append(url3)
```

### HXL Proxy

From the [HXL Proxy](http://proxy.hxlstandard.org), choose the "Append datasets" filter type, then add the URLs of up to 10 HXL datasets to append to the current one. Use the checkbox to exclude columns that don't appear in the current dataset.

!["Append datasets" filter from HXL Proxy.](http://www.clipular.com/c/4586661563334656.png?k=zyIKAPjoRpHc0kaQNVHy1iGoE7I)

