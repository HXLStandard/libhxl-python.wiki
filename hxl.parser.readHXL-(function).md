The **readHXL** function in [[hxl.parser (module)]] reads an entire [[HXLDataset|hxl.model.HXLDataset (class)]] into memory at once from a file or file-like source:

```
from hxl.parser import readHXL

dataset = readHXL(open('my-dataset.csv', 'r'))
```

In most cases, it's best to read a HXL dataset row-by-row using [[HXLReader|hxl.parser.HXLReader (class)]] to avoid using a lot of memory, and to let you start processing data without waiting for all of it to load, but there are special situations where it is necessary to have all of the data in memory at once (such as sorting, or looking up reference data on demand).

## Usage

```
readHXL(input, url=None)
```

Returns a [[HXLDataset|hxl.model.HXLDataset (class)]], or throws a [[HXLParseException|hxl.parser.HXLParseException (class)]] on error.

### Parameters

<table>
  <tr>
    <td><code>input</code></td>
    <td>required</td>
    <td>The input stream (Python [File object](https://docs.python.org/2/library/stdtypes.html#bltin-file-objects) from which to read the dataset.</td>
  </tr>
  <tr>
    <td><code>url</code></td>
    <td>optional</td>
    <td>The web URL of the dataset, to include in the [[HXLDataset|hxl.model.HXLDataset (class)]] object.</td>
  </tr>
</table>

