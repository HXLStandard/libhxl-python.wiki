The **writeHXL** function in [[hxl.parser (module)]] writes HXL data from any [[HXLDataProvider|hxl.model.HXLDataProvider (class)]] &mdash; such as a [[HXLDataset|hxl.model.HXLDataset (class)]], [[HXLReader|hxl.parser.HXLReader (class)]] or [[filter|hxl.filters (module)]] &mdash; to an output stream (a Python [File object](https://docs.python.org/2/library/stdtypes.html#bltin-file-objects)):

```
from hxl.parser import writeHXL

writeHXL(open('new-dataset.csv', 'w'), dataset)
```

This function is the normal way to terminate a chain of HXL processing filters and write the result to disk.

## Usage

```
writeHXL(output, source, showHeaders=True)
```

Raises a [[HXLParseException|hxl.parser.HXLParseException (class)]] on error.

### Parameters

<table>
  <tr>
    <td><code>output</code></td>
    <td>required</td>
    <td>A Python [File object](https://docs.python.org/2/library/stdtypes.html#bltin-file-objects) to which to serialise the HXL data.</td>
  </tr>
  <tr>
    <td><code>source</code></td>
    <td>required</td>
    <td>A class inheriting from [[HXLDataProvider|hxl.model.HXLDataProvider (class)]] (e.g. a parser, dataset, or filter) that can provide a stream of HXL data.</td>
  </tr>
  <tr>
    <td><code>showHeaders</code></td>
    <td>optional</td>
    <td>If <code>True</code> (the default), add a row of human-readable headers above the HXL hashtag row, if any headers are available.</td>
  </tr>
</table>
