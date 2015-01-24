The **hxl.model.HXLRow** class in [[hxl.model (module)]] represents a single row of HXL data, and is the class that you will use most frequently in your code. It includes the raw data for the row, the column definitions, and methods to look up values by HXL hashtag.  

For example, to print the value of the (first) column tagged <var>#org</var> in each row of a HXL dataset, you could use code like this:

```
for row in dataset:
    print row.get('#org')
```

You can also map a function over a row:

```
def process_value(value, column):
  # do something
  pass

row.map(process_value)
```

The row itself is iterable, so you can also go over its values like this:

```
for value in row:
    # do something
    pass
```

## Properties

<table>
  <tr>
    <td><code>values</code></td>
    <td>A list of simple string values for the row of data.</td>
  </tr>
  <tr>
    <td><code>columns</code></td>
    <td>A list of the [[HXLColumn|hxl.model.HXLColumn (class)]] objects that define the data (including the HXL hashtag).</td>
  </tr>
  <tr>
    <td><code>rowNumber</code></td>
    <td>The <em>logical</em> row number in the HXL data, starting with 0 for the first actual data row, and increasing by 1 for each row, or None if not available.</td>
  </tr>
  <tr>
    <td><code>sourceRowNumber</code></td>
    <td>The <em>physical</em> row number in the source file, starting with 0, or None if not available. This numbering includes any headers and the HXL hashtag row; use the value for debugging and error reporting.</td>
  </tr>
</table>

## Methods

<table>
  <tr>
    <td><code>__init__(columns, rowNumber=None, sourceRowNumber=None, values=[])</code></td>
    <td>Constructor. Use this if you need to create your own row programatically. The method will make a shallow copy of the <var>values</var> list (if provided).</td>
  </tr>
  <tr>
    <td><code>append(value)</code></td>
    <td>Append a new string to the existing <var>values</var> list. Used mainly during HXL parsing.</td>
  </tr>
  <tr>
    <td><code>get(tag, index=0, default=None)</code></td>
    <td>Look up a value by HXL tag. By default, looks up the first occurrence, but you can specify a different index. You can also specify the default value if there is no non-empty value in the row.</td>
  </tr>
  <tr>
    <td><code>getAll(tag)</code></td>
    <td>Return a list of <em>all</em> values with a specific HXL tag (e.g. "#org").  Will always return a list, even if there is only one value (or none).</td>
  </tr>
  <tr>
    <td><code>map(function)</code></td>
    <td>Map a function over the values in this row. The function will take two arguments: the value itself, and the [[HXLColumn|hxl.model.HXLColumn (class)]] object associated with it.</td>
  </tr>
  <tr>
    <td><code>__getitem__(index)</code></td>
    <td>Support for iteration/mapping in Python; you will not normally use this method.</td>
  </tr>
</table>