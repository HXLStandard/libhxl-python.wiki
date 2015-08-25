The [[hxlvalidate|hxlvalidate (command)]] command-line tool validates a HXL dataset against a simple, spreadsheet-style schema. This article describes the schema format.

## Schema hashtags

The schema is itself a HXL dataset, using the following hashtags:

<table>
  <tr>
    <th>#x_tag</th>
    <td>(Required) The name of the tag, including the "#" character (e.g. "#sector").</td>
  </tr>
  <tr>
    <th>#x_minoccur_num</th>
    <td>The minimum number of times a non-empty value for the tag must appear in each row of the dataset. Defaults to no minimum.</td>
  </tr>
  <tr>
    <th>#x_maxoccur_num</th>
    <td>The maximum number of times a non-empty value for the tag may appear in each row of the dataset. Defaults to no maximum.</td>
  </tr>
  <tr>
    <th>#x_datatype</th>
    <td>The type of data expected in the column under the HXL tag. Currently-allowed values are "text", "number", "url", "email", and "phone" ("date" coming soon). Defaults to no type checking.</td>
  </tr>
  <tr>
    <th>#x_minvalue_num</th>
    <td>The minimum value allowed when <var>#x_datatype</var> is "number". Defaults to no minimum value. Ignored for non-numeric datatypes.</td>
  </tr>
  <tr>
    <th>#x_maxvalue_num</th>
    <td>The maximum value allowed when <var>#x_datatype</var> is "number". Defaults to no maximum value. Ignored for non-numeric datatypes.</td>
  </tr>
  <tr>
    <th>#x_pattern</th>
    <td>A regular expression pattern that value must match (e.g. "^([0-9])(,[0-9])*$").</td>
  </tr>
  <tr>
    <th>#x_enumeration</th>
    <td>A list of allowed values, separated by "|" (e.g. "female|male").</td>
  </tr>
  <tr>
    <th>#x_caseinsenstive</th>
    <td>"1" if matches for patterns and enumerations should be case-insensitive.</td>
  </tr>
</table>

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

