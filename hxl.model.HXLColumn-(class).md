The **hxl.model.HXLColumn** class in [[hxl.model (module)]] represents the definition of a column in a HXL dataset, including the HXL tag, the language code, the original text header (if any), and debugging information.

The usual way to get information about a HXL column is through the _columns_ property of [[HXLRow|hxl.model.HXLRow (class)]] or any [[HXLDataProvider|hxl.model.HXLDataProvider (class)]] (such as [[HXLReader|hxl.parser.HXLReader (class)]] or [[HXLDataset|hxl.model.HXLDataset (class)]]):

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
    <td><code>hxlTag</code></td>
    <td>The HXL hashtag for the column, e.g. "#adm1".</td>
  </tr>
  <tr>
    <td><code>languageCode</code></td>
    <td>The ISO 639 <a href="http://hxlstandard.org/standard/tagging/#conventions.language">language code</a> for the column, e.g. "fr" for French, or <var>None</var> if not specified (the typical case).</td>
  </tr>
  <tr>
    <td><code>headerText</code></td>
    <td>The original human-readable header text that appeared above the hashtag, e.g. "Province name", or <var>None</var> if not specified.</td>
  </tr>
  <tr>
    <td><code>columnNumber</code></td>
    <td>The zero-based <em>logical</em> column number in the HXL dataset, after omitting columns that did not contain HXL hashtags, and normalising any use of <a href="http://hxlstandard.org/standard/tagging/#conventions.compact">compact disaggregated syntax</a>.</td>
  </tr>
  <tr>
    <td><code>sourceColumnNumber</code></td>
    <td>The zero-based <em>original</em> column number in the HXL dataset, before omitting untagged columns and expanding compact disaggregated syntax (use this to provide the user with error messages).</td>
  </tr>
</table>

### Methods

<table>
  <tr>
    <td><code>__init__(self, columnNumber=None, sourceColumnNumber=None, hxlTag=None, languageCode=None, headerText=None)</code></td>
    <td>Constructor, optionally defining the properties of a _HXLColumn_ object. Use this if you need to create your own columns programatically.</td>
  </tr>
  <tr>
    <td><code>getDisplayTag()</code></td>
    <td>Generate a complete HXL tag instance for this column by adding the language code, if any, e.g. "#adm1/fr". This method is useful mainly for producing HXL output.</td>
  </tr>
</table>
