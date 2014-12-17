The [[hxlvalidate|hxlvalidate (command)]] script validates a HXL dataset against a simple, spreadsheet-style schema. This article describes the schema format.

## Schema hashtags

The schema is itself a HXL dataset, using the following hashtags:

**#x_tag** (required) &mdash; the name of the tag, including the "#" character (e.g. "#sector").

**#x_minoccur_num** &mdash; the minimum number of times a non-empty value for the tag must appear in each row of the dataset. Defaults to no minimum.

**#x_maxoccur_num** &mdash; the maximum number of times a non-empty value for the tag may appear in each row of the dataset. Defaults to no maximum.

**#x_datatype** &mdash; the type of data expected in the column under the HXL tag. Currently-allowed values are "text", "number", "url", "email", and "phone" ("date" coming soon). Defaults to no type checking.

**#x_minvalue_num** &mdash; the minimum value allowed when _#x_datatype_ is "number". Defaults to no minimum value. Ignored for non-numeric datatypes.

**#x_maxvalue_num** &mdash; the maximum value allowed when _#x_datatype_ is "number". Defaults to no maximum value. Ignored for non-numeric datatypes.

**#x_pattern** &mdash; a regular expression pattern that value must match (e.g. "^([0-9])(,[0-9])*$").

**#x_enumeration** &mdash; a list of allowed values, separated by "|" (e.g. "female|male").

**#x_caseinsenstive** &mdash; "1" if matches for patterns and enumerations should be case-insensitive.

## Sample schema

Here is a simple sample schema:

<table>
<thead>
<tr>
<th>#x_tag</th>
<th>#x_minoccur_num</th>
<th>#x_maxoccur_num</th>
<th>#x_datatype</th>
<th>#x_enumeration</th>
</thead>
<tbody>

<tr>
<td>#org</td>
<td>1</td>
<td></td>
<td>text</td>
<td></td>
</tr>

<tr>
<td>#sector</td>
<td>1</td>
<td>1</td>
<td>text</td>
<td>WASH|Health|Education|CCCM|Protection</td>
</tr>

<tr>
<td>#subsector</td>
<td></td>
<td></td>
<td>text</td>
<td></td>
</tr>

<tr>
<td>#country</td>
<td>1</td>
<td>1</td>
<td>text</td>
<td>Guinea|Liberia|Sierra Leone</td>
</tr>

<tr>
<td>#adm1</td>
<td></td>
<td></td>
<td>text</td>
<td></td>
</tr>

</tbody>
</table>

## Usage

You could validate a dataset against this schema using the following command:

```
hxlvalidate --schema MYSCHEMA.csv MYDATASET.csv > errors.txt
```

