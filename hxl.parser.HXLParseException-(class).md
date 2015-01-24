The **HXLParseException** in [[hxl.parser (module)]] is a [Python exception class](https://docs.python.org/2/tutorial/errors.html#exceptions) containing information about an encoding error in the source file/resource for a HXL dataset: both [[hxl.parser.HXLReader (class)]] and [[hxl.parser.readHXL (function)]] raise the exception if they are unable to process a HXL file:

```
from hxl.parser import HXLReader, HXLParseException

source = HXLReader(open('my-dataset.csv', 'r'))
try:
    for row in source:
        do_something(row)
except HXLParseException as e:
    print "Error: " + e.message + ", in row " + str(e.sourceRowNumber)
```

Note that this exception applies only to basic HXL format errors, not to higher-level errors (like the wrong datatype with a tag): to detect that kind of error, use [[hxl.schema (module)]] and [[hxl.schema.HXLValidationException (class)]].

## Properties

<table>
  <tr>
    <td><code>message</code></td>
    <td>The error message.</td>
  </tr>
  <tr>
    <td><code>sourceRowNumber</code></td>
    <td>The raw, zero-based row number in the source file, or <code>None</code> if unavailable.</td>
  </tr>
  <tr>
    <td><code>sourceColumnNumber</code></td>
    <td>The raw, zero-based column number in the source file, or <code>None</code> if unavailable.</td>
  </tr>
</table>

## Methods

<table>
  <tr>
    <td><code>__init__(message, sourceRowNumber=None, sourceColumnNumber=None)</code></td>
    <td>Constructor.</td>
  </tr>
</table>