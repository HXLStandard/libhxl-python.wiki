The **hxl.model** module in [[libhxl-python|Home]] describes the structure of an in-memory HXL document.  It includes the following classes:

<table>
  <tr>
    <th><i>[[HXLDataProvider|hxl.model.HXLDataProvider (class)]]</i></th>
    <td>abstract base class for any source of HXL column/row data (such as a parser, a filter, or a database-export module).</td>
  </tr>
  <tr>
    <th>[[HXLDataset|hxl.model.HXLDataset (class)]]</th>
    <td>top-level container for a HXL dataset (used only when holding an entire dataset in memory; typically, you process a dataset row by row).</td>
  </tr>
  <tr>
    <th>[[HXLColumn|hxl.model.HXLColumn (class)]]</th>
    <td>definition of a column in a HXL dataset, including the HXL tag, the language code, the original text header (if any), and debugging information.</td>
  </tr>
  <tr>
    <th>[[HXLRow|hxl.model.HXLRow (class)]]</th>
    <td>a row of data in a HXL dataset, with links to the appropriate column definitions. This class also lets you look up values by tag (rather than just position).</td>
  </tr>
</table>

