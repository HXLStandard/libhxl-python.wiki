The [[hxlvalidate|hxlvalidate (command)]] command-line tool validates a HXL dataset against a simple, spreadsheet-style schema. This article describes the schema format.

## Schema hashtags

The schema is itself a HXL dataset, using the following hashtags:

<table>
  <tr>
    <th>#valid_tag</th>
    <td>(Required) The name of the tag, including the "#" character (e.g. "#sector").</td>
  </tr>
  <tr>
    <th>#valid_required</th>
    <td>Without the +min or +max attributes, a truthy value (like "1") means simply that the value is required.</td>
  </tr>
  <tr>
    <th>#valid_required+min</th>
    <td>The minimum number of times a non-empty value for the tag must appear in each row of the dataset. Defaults to no minimum.</td>
  </tr>
  <tr>
    <th>#valid_required+max</th>
    <td>The maximum number of times a non-empty value for the tag may appear in each row of the dataset. Defaults to no maximum.</td>
  </tr>
  <tr>
    <th>#valid_datatype</th>
    <td>The type of data expected in the column under the HXL tag. Currently-allowed values are "text", "number", "url", "email", and "phone" ("date" coming soon). Defaults to no type checking.</td>
  </tr>
  <tr>
    <th>#valid_value+min</th>
    <td>The minimum value allowed when <var>#valid_datatype</var> is "number". Defaults to no minimum value. Ignored for non-numeric datatypes.</td>
  </tr>
  <tr>
    <th>#valid_value+max</th>
    <td>The maximum value allowed when <var>#valid_datatype</var> is "number". Defaults to no maximum value. Ignored for non-numeric datatypes.</td>
  </tr>
  <tr>
    <th>#valid_value+regex</th>
    <td>A regular expression pattern that value must match (e.g. "^([0-9])(,[0-9])*$").</td>
  </tr>
  <tr>
    <th>#valid_value+list</th>
    <td>A list of allowed values, separated by "|" (e.g. "female|male").</td>
  </tr>
  <tr>
    <th>#valid_value+case</th>
    <td>"1" if matches for patterns and enumerations should be case-insensitive.</td>
  </tr>
  <tr>
    <th>#valid_severity</th>
    <td>The severity of the error, for user feedback. Allowed values are "info", "warning", or "error" (the default).</td>
  </tr>
  <tr>
    <th>#description</th>
    <td>A human-readable description of the error, to provide user feedback.</td>
  </tr>
</table>

## Sample schema

Here is a simple sample schema:

<table>
<thead>
<tr>
<th>#valid_tag</th>
<th>#valid_severity</th>
<th>#valid_required+min</th>
<th>#valid_required+max</th>
<th>#valid_datatype</th>
<th>#valid_value+list</th>
<th>#description</th>
</thead>
<tbody>

<tr>
<td>#org</td>
<td>error</td>
<td>1</td>
<td></td>
<td>text</td>
<td></td>
<td>You must provide the name of the organisation doing the work.</td>
</tr>

<tr>
<td>#sector</td>
<td>error</td>
<td>1</td>
<td>1</td>
<td>text</td>
<td>WASH|Health|Education|CCCM|Protection</td>
<td>You must provide the primary cluster for the activity.</td>
</tr>

<tr>
<td>#subsector</td>
<td>info</td>
<td></td>
<td></td>
<td>text</td>
<td></td>
<td>Adding a subsector allows better aid coordination.</td>
</tr>

<tr>
<td>#country</td>
<td>error</td>
<td>1</td>
<td>1</td>
<td>text</td>
<td>Guinea|Liberia|Sierra Leone</td>
<td>You must specify the country where the work is taking place.</td>
</tr>

<tr>
<td>#adm1</td>
<td>warning</td>
<td>1</td>
<td></td>
<td>text</td>
<td></td>
<td>We strongly encourage specifying the administrative subdivision as well as the country.</td>
</tr>

</tbody>
</table>

## Usage

You could validate a dataset against this schema using the following command:

```
hxlvalidate --schema MYSCHEMA.csv MYDATASET.csv > errors.txt
```

