The **hxl.model** module in [[libhxl-python|Home]] describes the structure of an in-memory HXL document.  It includes the following classes:

* [hxl.model.HXLDataset](#hxlmodelhxldataset) &mdash; top-level container for a HXL dataset (used only when holding an entire dataset in memory; typically, you process a dataset row by row).
* [hxl.model.HXLColumn](#hxlmodelhxlcolumn) &mdash; definition of a column in a HXL dataset, including the HXL tag, the language code, the original text header (if any), and debugging information.
* [hxl.model.HXLRow](#hxlmodelhxlrow) &mdash; a row of data in a HXL dataset, with links to the appropriate column definitions. This class also lets you look up values by tag (rather than just position).

_HXLRow_ is the most important class for typical HXL processing: the hxl.parser.HXLReader class returns one row at a time as it reads through a HXL dataset.

## hxl.model.HXLDataset

_TODO_

### Properties

<table>
  <tr>
    <th>columns</th>
    <td>A list of the [HXLColumn](#hxlmodelHXLRow) objects defining the columns in the dataset.</td>
  </tr>
  <tr>
    <th>rows</th>
    <td>A list of the [HXLRow](#hxlmodelHXLRow) objects that make up the dataset.</td>
  </tr>
  <tr>
    <th>url</th>
    <td>The URL of the dataset (if available).</td>
  </tr>
  <tr>
    <th>headers</th>
    <td>A list of the header strings extracted from the ``columns`` property.</td>
  </tr>
  <tr>
    <th>tags</th>
    <td>A list of the tag strings extracted from the ``columns`` property.</td>
  </tr>
</table>

### Methods

<table>
  <tr>
    <th>__init__(self, url=None)</th>
    <td>Constructor, optionally include the dataset's URL for the ``url`` property.</td>
  </tr>
</table>

## hxl.model.HXLColumn

The usual way to get information about a HXL column is through the _columns_ property of the [hxl.model.HXLRow](#hxlmodelhxlrow) class:

```
# From a HXLRow object
for row.columns as column:
    print "Column " + column.columnNumber
    print "  Hashtag: " + column.hxlTag
    print "  Language code: " + column.languageCode
    print "  Original header text: " + column.headerText
    print "  Original column number: " + column.sourceColumnNumber
    print "  As displayed in a HXL dataset: " + column.getDisplayTag()
```

### Properties

<table>
  <tr>
    <th>hxlTag</th>
    <td>The HXL hashtag for the column, e.g. "#adm1".</td>
  </tr>
  <tr>
    <th>languageCode</th>
    <td>The ISO 639 <a href="http://hxlstandard.org/standard/tagging/#conventions.language">language code</a> for the column, e.g. "fr" for French, or <var>None</var> if not specified (the typical case).</td>
  </tr>
  <tr>
    <th>headerText</th>
    <td>The original human-readable header text that appeared above the hashtag, e.g. "Province name", or <var>None</var> if not specified.</td>
  </tr>
  <tr>
    <th>columnNumber</th>
    <td>The zero-based <em>logical</em> column number in the HXL dataset, after omitting columns that did not contain HXL hashtags, and normalising any use of <a href="http://hxlstandard.org/standard/tagging/#conventions.compact">compact disaggregated syntax</a>.</td>
  </tr>
  <tr>
    <th>sourceColumnNumber</th>
    <td>The zero-based <em>original</em> column number in the HXL dataset, before omitting untagged columns and expanding compact disaggregated syntax (use this to provide the user with error messages).</td>
  </tr>
</table>

### Methods

<table>
  <tr>
    <th>getDisplayTag()</th>
    <td>Recreate a display tag for this column by adding the language code, if any, e.g. "#adm1/fr". This method is useful mainly for producing HXL output.</td>
  </tr>
</table>

## hxl.model.HXLRow

_TODO_
