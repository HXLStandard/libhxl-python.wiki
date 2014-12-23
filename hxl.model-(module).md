The **hxl.model** module in [[libhxl-python|Home]] describes the structure of an in-memory HXL document.  It includes the following classes:

* [hxl.model.HXLDataset](#hxlmodelhxldataset) &mdash; top-level container for a HXL dataset (used only when holding an entire dataset in memory; typically, you process a dataset row by row).
* [hxl.model.HXLColumn](#hxlmodelhxlcolumn) &mdash; definition of a column in a HXL dataset, including the HXL tag, the original text header (if any), and debugging information.
* [hxl.model.HXLRow](#hxlmodelhxlrow) &mdash; a row of data in a HXL dataset, with links to the appropriate column definitions. This class also lets you look up values by tag (rather than just position).

_HXLRow_ is the most important class for typical HXL processing: the hxl.parser.HXLReader class returns one row at a time as it reads through a HXL dataset.

## hxl.model.HXLDataset

_TODO_

## hxl.model.HXLColumn

_TODO_

## hxl.model.HXLRow

_TODO_
