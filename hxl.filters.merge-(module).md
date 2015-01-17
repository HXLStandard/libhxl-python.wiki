This module includes **HXLMergeFilter,** a [[composable HXL filter class|hxl.filters (module)]].

The class reads input from a HXL data source, and then merges data found in a _second_ data source.  See [[hxlmerge (command)]] for more information on operations and outputs.

## Constructor arguments

<table>
  <tr>
    <th>source</th>
    <td>required</td>
    <td>The main HXL data source, e.g. an instance of [[hxl.parser.HXLReader|hxl.parser (module)]] or another composable filter.</td>
  </tr>
  <tr>
    <th>merge_source</th>
    <td>required</td>
    <td>A second HXL data source, from which to pull information selectively.</td>
  </tr>
  <tr>
    <th>keys</th>
    <td>required</td>
    <td>A list of HXL hashtags that act as shared keys between the two datasets, e.g. <code>['#adm1_id', '#adm2_id']</code>.</td>
  </tr>
  <tr>
    <th>tags</th>
    <td>required</td>
    <td>A list of HXL hashtags for columns to copy from the second dataset into each matching row of the first, e.g. <code>['#adm1', '#adm2']</code>.</td>
  </tr>
</table>

## Example

Add district and subdistrict names from ``districts.csv`` to the primary dataset ``activities.csv``, using the p-codes for the districts and subdistricts as shared keys:

```
import sys
from hxl.filters.merge import HXLMergeFilter
from hxl.parser import HXLReader, writeHXL

# read the main dataset from activities.csv
source = HXLReader(open('activities.csv', 'r'))

# read the merge dataset from districts.csv
merge_source = HXLReader(open('districts.csv', 'r'))

# list of shared keys
keys = ['#adm1_id', '#adm2_id']

# list of tags to merge into the main dataset
tags = ['#adm1', '#adm2']

# set up the filter
filter = HXLMergeFilter(source, merge_source, keys, tags)

# write to standard output
writeHXL(sys.stdout, filter)
```

If ``activities.csv`` were

<table>
  <thead>
    <tr>
      <th>#org</th>
      <th>#sector</th>
      <th>#adm1_id</th>
      <th>#adm2_id</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Org A</td>
      <td>Health</td>
      <td>01</td>
      <td>007</td>
    </tr>
    <tr>
      <td>Org B</td>
      <td>WASH</td>
      <td>02</td>
      <td>003</td>
    </tr>
    <tr>
      <td>Org C</td>
      <td>Protection</td>
      <td>02</td>
      <td>007</td>
    </tr>
    <tr>
      <td>Org D</td>
      <td>Education</td>
      <td>01</td>
      <td>007</td>
    </tr>
  </tbody>
</table>

and ``districts.csv`` included

<table>
  <thead>
    <tr>
      <th>#adm1_id</th>
      <th>#adm1</th>
      <th>#adm2_id</th>
      <th>#adm2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>01</td>
      <td>Coast District</td>
      <td>007</td>
      <td>Capital Subdistrict</td>
    </tr>
    <tr>
      <td>02</td>
      <td>Mountain District</td>
      <td>003</td>
      <td>Foothill Subdistrict</td>
    </tr>
    <tr>
      <td>02</td>
      <td>Mountain District</td>
      <td>007</td>
      <td>Plateau Subdistrict</td>
    </tr>
  </tbody>
</table>

then the result of the merge would be

<table>
  <thead>
    <tr>
      <th>#org</th>
      <th>#sector</th>
      <th>#adm1_id</th>
      <th>#adm2_id</th>
      <th>#adm1</th>
      <th>#adm2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Org A</td>
      <td>Health</td>
      <td>01</td>
      <td>007</td>
      <td>Coast District</td>
      <td>Capital Subdistrict</td>
    </tr>
    <tr>
      <td>Org B</td>
      <td>WASH</td>
      <td>02</td>
      <td>003</td>
      <td>Mountain District</td>
      <td>Foothill Subdistrict</td>
    </tr>
    <tr>
      <td>Org C</td>
      <td>Protection</td>
      <td>02</td>
      <td>007</td>
      <td>Mountain District</td>
      <td>Plateau Subdistrict</td>
    </tr>
    <tr>
      <td>Org D</td>
      <td>Education</td>
      <td>01</td>
      <td>007</td>
      <td>Coast District</td>
      <td>Capital Subdistrict</td>
    </tr>
  </tbody>
</table>

