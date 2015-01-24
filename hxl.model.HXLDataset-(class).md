The **hxl.model.HXLDataset** class in [[hxl.model (module)]] represents an in-memory HXL dataset. Normally, it is more efficient to process a HXL dataset row by row using [[HXLParser|hxl.parser.HXLReader (class)]], but some operations (such as sorting or lookup) require holding the whole dataset in memory at once.

A _HXLDataset_ is a [[HXLDataProvider|hxl.model.HXLDataProvider (class)]], and will return [[HXLRow|hxl.model.HXLRow (class)]] objects if you iterate over it:

```
for row in dataset:
    # do something with the row
```

The <var>hxl.parser.readHXL</var> method is the normal way to obtain a complete, in-memory HXL dataset from a CSV file:

```
from hxl.parser import readHXL
dataset = readHXL(open('dataset-in', 'r'))
```

## Properties

<table>
  <tr>
    <td><code>columns</code></td>
    <td>A list of the [[HXLColumn|hxl.model.HXLColumn (class)]] objects defining the columns in the dataset.</td>
  </tr>
  <tr>
    <td><code>rows</code></td>
    <td>A list of the [[HXLRow|hxl.model.HXLRow (class)]]</a> objects that make up the dataset.</td>
  </tr>
  <tr>
    <td><code>url</code></td>
    <td>The URL of the dataset (if available).</td>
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
    <td><code>__init__(self, url=None, columns=[], rows=[])</code></td>
    <td>Constructor, optionally including the dataset's URL for the <var>url</var> property, and lists of columns and rows in the dataset.</td>
  </tr>
  <tr>
    <td><code>next()</code></td>
    <td>Return the next [[HXLRow|hxl.model.HXLRow (class)]] in the dataset.</td>
  </tr>
</table>
