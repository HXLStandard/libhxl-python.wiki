The `hxlvalidate` script validates a HXL dataset against a schema. The schema is itself a HXL dataset, using the following tags:

**#x_tag** (required) &mdash; the name of the tag, including the "#" character (e.g. "#sector").

**#x_minoccur_num** &mdash; the minimum number of times a non-empty value for the tag must appear in each row of the dataset. Defaults to no minimum.

**#x_maxoccur_num** &mash; the maximum number of times a non-empty value for the tag may appear in each row of the dataset. Defaults to no maximum.

**#x_datatype** &mdash; the type of data expected in the column under the HXL tag. Currently-allowed values are "text", "number", "url", "email", and "phone" ("date" coming soon). Defaults to no type checking.

**#x_minvalue_num** &mdash; the minimum value allowed when _#x_datatype_ is "number". Defaults to no minimum value. Ignored for non-numeric datatypes.

**#x_maxvalue_num** &mdash; the maximum value allowed when _#x_datatype_ is "number". Defaults to no maximum value. Ignored for non-numeric datatypes.

**#x_pattern** &mdash; a regular expression pattern that value must match (e.g. "^([0-9])(,[0-9])*$").

**#x_enumeration** &mdash; a list of allowed values, separated by "|" (e.g. "female|male").

**#x_caseinsenstive** &mdash; "1" if matches for patterns and enumerations should be case-insensitive.

