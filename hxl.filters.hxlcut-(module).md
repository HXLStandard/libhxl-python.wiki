This module includes **HXLCutFilter,** a [[composable HXL filter class|hxl.filters (module)]].

The class reads input from a HXL data source, and then removes selected columns, e.g. to redact confidential or irrelevant information before public release.  See [[hxlcut (command)]] for more information on operations and outputs.

## Constructor arguments

<table>
  <tr>
    <th>source</th>
    <td>required</td>
    <td>The HXL data source, e.g. an instance of [[hxl.parser.HXLReader|hxl.parser (module)]] or another composable filter.</td>
  </tr>
  <tr>
    <th>include_tags</th>
    <td>optional</td>
    <td>A whitelist of HXL tag to preserve in the output, e.g. <code>['#country', '#sector', '#org']</code>. If you provide a non-empty list for this parameter, then any tags <i>not in</i> the list will be removed from the output.</td>
  </tr>
  <tr>
    <th>exclude_tags</th>
    <td>optional</td>
    <td>A blacklist of HXL tags to remove from the output, e.g. <code>['#name', '#email', '#phone']</code>.  If you provide a non-empty list for this parameter, then any tags <i>in</i> the list will be removed from the output.</td>
  </tr>
</table>

If you provide parameters for both <var>include_tags</var> and <var>exclude_tags</var>, then <var>exclude_tags</var> will further restrict <var>include_tags</var>.

## Example

This example removes columns tagged #name, #email, and #phone from a HXL dataset.

```
import sys
from hxl.filters.hxlcut import HXLCutFilter
from hxl.parser import HXLReader, writeHXL

# read from standard input
source = HXLReader(sys.stdin)

# blacklist of columns to exclude
exclude_tags = ['#name', '#email', '#phone']

# set up the filter
filter = HXLCutFilter(source, exclude_tags)

# write to standard output
writeHXL(sys.stdout, filter)
```
