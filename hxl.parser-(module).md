The **hxl.parser** module in [[libhxl-python|Home]] defines classes and a function for parsing HXL-tagged data from a file (or file-like source). It includes the following items:

* [[HXLReader|hxl.parser.HXLReader (class)]] &mdash; class to process a HXL resource line-by-line, without storing all of it in memory.
[[HXLDataset|hxl.model.HXLDataset (class)]] to an output stream.
* [[HXLParseException|hxl.parser.HXLParseException (class)]] &mdash; exception thrown when there is an error in the HXL resource being read.
* [[readHXL()|hxl.parser.readHXL (function)]] &mdash; function to read a complete [[HXLDataset|hxl.model.HXLDataset (class)]] from a Python [File object](https://docs.python.org/2/library/stdtypes.html#file-objects) into memory.
* [[writeHXL()|hxl.parser.writeHXL (function)]] &mdash; function to write a [[HXLDataset|hxl.model.HXLDataset (class)]] to a Python [File object](https://docs.python.org/2/library/stdtypes.html#file-objects).

## Best practice: _HXLReader_ vs _readHXL_

Most of the time, you should use the [[HXLReader|hxl.parser.HXLReader (class)]] class rather than the [[readHXL|hxl.parser.readHXL (function)]] function. Especially when you're processing a very large dataset (e.g. tens or hundreds of thousands of rows), _HXLReader_ makes efficient use of memory by holding only one row at a time:

```
from hxl.parser import HXLReader

source = HXLReader(open('my-dataset.csv', 'r'))
for row in source:
    process_my_row(row)
```

In some cases, however &mdash; such as sorting, or when you need the whole dataset in memory for lookups &mdash; you can read an entire [[HXLDataset|hxl.model.HXLDataset (class)]] into memory at once. In general, you should do this only with relative-small datasets (e.g. a dataset used to look up values to merge with a larger one):

```
from hxl.parser import readHXL

dataset = readHXL(open('my-dataset.csv', 'r'))
process_my_dataset(dataset)
```


