The **readHXLSchema** function in [[hxl.schema (module)]] reads a [[HXLSchema|hxl.schema.HXLSchema (class)]] object into memory from a [[HXLDataProvider|hxl.model.HXLDataProvider (class)]] (such as a [[HXLReader|hxl.parser.HXLReader (class)]] or a filter):

```
from hxl.parser import HXLReader
from hxl.schema import readHXLSchema

schema_source = HXLReader(open('my-schema.csv', 'r'))
schema = readHXLSchema(schema_source)
```

## Usage

```
readHXLSchema(source=None)
```

If you do not specify the <var>source</var> parameter, the function will read an internal default schema.

Returns a [[HXLSchema|hxl.schema.HXLSchema (class)]] object or raises a [[HXLParseException|hxl.parser.HXLParseException (class)]] if there is an error in the source.

## Parameters

<table>
  <tr>
    <td><code>source</code></td>
    <td>optional</td>
    <td>A [[HXLDataProvider|hxl.model.HXLDataProvider (class)]] from which to read the schema, e.g. a [[HXLReader|hxl.parser.HXLReader (class)]], [[HXLDataset|hxl.model.HXLDataset (class)]], or [[filter|hxl.filters (module)]].</td>
  </tr>
</table>