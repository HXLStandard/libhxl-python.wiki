libhxl current uses **row queries** for the _hxlselect_ command-line script, and the _with_rows()_ and _without_rows()_ filters, but will likely extend them to other uses in the future.  The query selects a row by combining a [[tag pattern|tag patterns]] with an _operator_ and a _value,_ like this:

```
org+name=UNICEF
```

This query selects every row where the value "UNICEF" appears in a column that matches the tag pattern "org+name" (note that the tag pattern omits the initial '#' &mdash; it is optional in queries and most other places that tag patterns appear.)  

## Operators

The following operators are available:

<table>
  <thead>
    <tr>
      <th>Operator</th>
      <th>Description</th>
      <th>Example</th>
    </tr>
  <tbody>
    <tr>
      <td><b><code>=</code></b></td>
      <td>The value appears in a column matching the tag pattern.</td>
      <td><code>org+name=UNICEF</code></td>
    </tr>
    <tr>
      <td><b><code>!=</code></b></td>
      <td>The value does not appear in a column matching the tag pattern.</td>
      <td><code>status+code!=completed</code></td>
    </tr>
    <tr>
      <td><b><code>&lt;</code></b></td>
      <td>The content of the column is numerically or lexically less than the value provided.</td>
      <td><code>targeted&lt;300</code></td>
    </tr>
    <tr>
      <td><b><code>&lt;=</code></b></td>
      <td>The content of the column is numerically or lexically less than or equal to the value provided.</td>
      <td><code>population+f&lt;=20000</code></td>
    </tr>
    <tr>
      <td><b><code>&gt;</code></b></td>
      <td>The content of the column is numerically or lexically great than the value provided.</td>
      <td></td>
    </tr>
    <tr>
      <td><b><code>&gt;=</code></b></td>
      <td>The content of the column is numerically or lexically great than or equal to the value provided.</td>
      <td></td>
    </tr>
    <tr>
      <td><b><code>~</code></b></td>
      <td>The content of the column matches the regular expression provided.</td>
      <td>activity.name~vaccination</td>
    </tr>
    <tr>
      <td><b><code>!~</code></b></td>
      <td>The content of the column does <em>not</em> match the regular expression provided.</td>
      <td>status!~(planned|completed)</td>
    </tr>
  </tbody>
</table>

