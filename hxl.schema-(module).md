The **hxl.schema** module in [[libhxl-python|Home]] defines classes and a function for validating HXL data against a [[simple schema|HXL schemas]]. Typical usage is like this:

```
from hxl.schema import readHXLSchema

def callback(e):
  # do something with a validation error

schema_source = HXLReader(open('my-schema.csv', 'r'))
schema = readHXLSchema(source)

data_source = HXLReader(open('my-dataset.csv', 'r'))
schema.callback = callback
schema.validate(data_source)
```