The **hxl.parser.HXLReader** class in [[hxl.parser (module)]] parses HXL data from a file or file-like source (e.g. a web resource) and then allows the caller to iterate through a list of [[HXLRow|hxl.model.HXLRow (class)]] objects:

```
from hxl.parser import HXLReader

source = HXLReader(open('my-dataset.csv', 'r'))
for row in source:
    do_something(row)
```

As a [[HXLDataProvider|hxl.model.HXLDataProvider (class)]], _HXLReader_ offers a very memory-efficient way to process HXL data. Even if a dataset contains tens or hundreds of thousands of rows, the class holds only one row in memory at a time. If you need to read an entire HXL dataset into memory at once, use [[hxl.parser.readHXL (function)]] instead.

## Properties

<table>
  <tr>
    <td><code>columns</code></td>
    <td>A list of the [[HXLColumn|hxl.model.HXLColumn (class)]] objects defining the columns in the dataset (inherited from [[HXLDataProvider|hxl.model.HXLDataProvider (class)]])..</td>
  </tr>
  <tr>
    <td><code>headers</code></td>
    <td>A list of the header strings extracted from the <var>columns</var> property (inherited from [[HXLDataProvider|hxl.model.HXLDataProvider (class)]]).</td>
  </tr>
  <tr>
    <td><code>tags</code></td>
    <td>A list of the tag strings extracted from the <var>columns</var> property (inherited from [[HXLDataProvider|hxl.model.HXLDataProvider (class)]]).</td>
  </tr>
  <tr>
    <td><code>displayTags</code></td>
    <td>A list of fully-rendered HXL tags (with language codes) extracted from the <var>columns</var> (inherited from [[HXLDataProvider|hxl.model.HXLDataProvider (class)]]).</td>
  </tr>
  <tr>
    <td><code>hasHeaders</code></td>
    <td><code>True</code> if any of the <var>columns</var> has a non-empty <var>headerString</var> (inherited from [[HXLDataProvider|hxl.model.HXLDataProvider (class)]]).</td>
  </tr>
</table>

## Methods

<table>
  <tr>
    <td><code>__init__(input)</code></td>
    <td>Read HXL data from the input source provided (e.g. a file input stream).</td>
  </tr>
  <tr>
    <td><code>next()</code></td>
    <td>Return the next [[HXLRow|hxl.model.HXLRow (class)]] in the dataset.</td>
  </tr>
</table>
