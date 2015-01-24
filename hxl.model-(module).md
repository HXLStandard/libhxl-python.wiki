The **hxl.model** module in [[libhxl-python|Home]] describes the structure of an in-memory HXL document.  It includes the following classes:

* [[HXLDataProvider|hxl.model.HXLDataProvider (class)]] &mdash; abstract base class for any source of HXL column/row data (such as a parser, a filter, or a database-export module).
* [[HXLDataset|hxl.model.HXLDataset (class)]] &mdash; top-level container for a HXL dataset (used only when holding an entire dataset in memory; typically, you process a dataset row by row).
* [[HXLColumn|hxl.model.HXLColumn (class)]] &mdash; definition of a column in a HXL dataset, including the HXL tag, the language code, the original text header (if any), and debugging information.
* [[HXLRow|hxl.model.HXLRow (class)]] &mdash; a row of data in a HXL dataset, with links to the appropriate column definitions. This class also lets you look up values by tag (rather than just position).

