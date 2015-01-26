The **hxl.schema** module in [[libhxl-python|Home]] defines classes and a function for validating HXL data against a [[simple schema|HXL schemas]]. 

<table>
  <tr>
    <th>[[readHXLSchema()|hxl.schema.readHXLSchema (function)]]</th>
    <td>Read a <var>HXLSchema</var> object from a [[HXL data source|hxl.model.HXLDataProvider (class)]].</td>
  </tr>
  <tr>
    <th>[[HXLSchema|hxl.schema.HXLSchema (class)]]</th>
    <td>A loaded HXL schema, which can validate a dataset all at once or row by row.</td>
  </tr>
  <tr>
    <th>[[HXLSchemaRule|hxl.schema.HXLSchemaRule (class)]]</th>
    <td>A single validation rule inside a <var>HXLSchema</var>. You should not normally need to use this class, unless you're constructing a schema programatically.</td>
  </tr>
  <tr>
    <th>[[HXLValidationException|hxl.schema.HXLValidationException (class)]]</th>
    <td>An object containing a validation error. Normally, you receive this through a callback rather than catching it, so that the <var>HXLValidate</var> class can report multiple errors.</td>
  </tr>
</table>

## Validating HXL

Typical usage is like this:

```
from hxl.parser import HXLReader
from hxl.schema import readHXLSchema

def callback(e):
  # do something with a validation error

schema_source = HXLReader(open('my-schema.csv', 'r'))
schema = readHXLSchema(source)

data_source = HXLReader(open('my-dataset.csv', 'r'))
schema.callback = callback
schema.validate(data_source)
```