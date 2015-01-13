This module includes **HXLFilterFilter,** a [[composable HXL filter class|hxl.filters (module)]].

The class reads input from a HXL data source, and then removes selected rows, e.g. to restrict data to a single sector or geographical region.  See [[hxlfilter (command)]] for more information on operations and outputs.

## Constructor arguments

<table>
  <tr>
    <th>source</th>
    <td>required</td>
    <td>The HXL data source, e.g. an instance of [[hxl.parser.HXLReader|hxl.parser (module)]] or another composable filter.</td>
  </tr>
  <tr>
    <th>filters</th>
    <td>optional</td>
    <td>A list of filter expressions (see below) to apply to the data, e.g. <code>[('#sector', operator.eq, 'WASH'), ('#sector', operator.eq, 'Health')]</code>. A row that passes <i>any</i> filter expressions (logical OR) will appear in the output.</td>
  </tr>
  <tr>
    <th>invert</th>
    <td>optional</td>
    <td>A boolean flag to reverse the sense of the filter, so that only rows that fail <i>all</i> filter expressions will appear in the output.</td>
  </tr>
</table>

## Filter expressions

A filter consists of a three-part sequence containing a HXL hashtag name, an operator, and a value, such as <code>('#sector', operator.eq, 'WASH')</code>. The class supports several standard operators (from the Python <var>operator</var> module) together with two custom operators for regular-expression matching:

<table>
  <tr>
    <th>operator.eq</th>
    <td>Equals</td>
  </tr>
  <tr>
    <th>operator.ne</th>
    <td>Does not equal</td>
  </tr>
  <tr>
    <th>operator.lt</th>
    <td>Less than</td>
  </tr>
  <tr>
    <th>operator.le</th>
    <td>Less than or equal to</td>
  </tr>
  <tr>
    <th>operator.gt</th>
    <td>Greater than</td>
  </tr>
  <tr>
    <th>operator.ge</th>
    <td>Greater than or equal to</td>
  </tr>
  <tr>
    <th>hxl.filters.hxlfilter.operator_re</th>
    <td>Matches [regular expression](https://docs.python.org/2/library/re.html).</td>
  </tr>
  <tr>
    <th>hxl.filters.hxlfilter.operator_nre</th>
    <td>Does not match regular expression.</td>
  </tr>
</table>

## Example

This example filters a HXL dataset to include only rows where the #sector is "WASH":

```
import sys
import operator
from hxl.filters.hxlfilter import HXLFilterFilter
from hxl.parser import HXLReader, writeHXL

# read from standard input
source = HXLReader(sys.stdin)

# list of filters
filter_exps = [('#sector', operator.eq, 'WASH')]

# set up the filter
filter = HXLFilterFilter(source, filter_exps)

# write to standard output
writeHXL(sys.stdout, filter)
```
