This module includes **HXLCountFilter,** a [[composable HXL filter class|hxl.filters (module)]].

The class reads input from a HXL data source, and then counts the unique combinations of values for the <var>tags</var> provided. It can also optionally calculate sum, average, minimum, and maximum for an associated numeric value.  See [[hxlcount (command)]] for more information on operations and outputs.

## Constructor arguments

<table>
  <tr>
    <th>source</th>
    <td>required</td>
    <td>The HXL data source, e.g. an instance of [[hxl.parser.HXLReader|hxl.parser (module)]] or another composable filter.</td>
  </tr>
  <tr>
    <th>tags</th>
    <td>required</td>
    <td>A list of HXL tag strings, including the initial hash mark, e.g. <code>['#adm1', '#sector']</code>. The filter will count the unique combinations of values for these hashtags.</td>
  </tr>
  <tr>
    <th>aggregate_tag</th>
    <td>optional</td>
    <td>A numeric HXL hashtag for aggregates, including the initial hash mark, e.g. <code>'#affected_num'</code>. If you provide this parameter, the class will calculate the sum, average (mean), minimum, and maximum value for each combination of the <var>tags</var> found.</td>
  </tr>
</table>

## Example

This example counts the number of times each unique combination of #adm1 and #sector values occurs in a HXL dataset, and also calculates aggregate values (sum, average, minimum, and maximum) for #affected_num associated with each combination.

```
import sys
from hxl.filters.hxlcount import HXLCountFilter
from hxl.parser import HXLReader, writeHXL

# read from standard input
source = HXLReader(sys.stdin)

# define the parameters
tags = ['#adm1', '#sector']
aggregate_tag = '#affected_num'

# create a filter
filter = HXLCountFilter(source, tags, aggregate_tag)

# write to standard output
writeHXL(sys.stdout, filter)
```
