libhxl current uses **row queries** for the _hxlselect_ command-line script, and the _with_rows()_ and _without_rows()_ filters, but will likely extend them to other uses in the future.  The query selects a row by combining a [[tag pattern|tag patterns]] with an _operator_ and a _value,_ like this:

```
org+name=unicef
```

This query selects every row where the value "unicef" (case-insensitive) appears in a column that matches the tag pattern "org+name" (note that the tag pattern omits the initial '#' &mdash; it is optional in queries and most other places that tag patterns appear.)  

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
      <td><code>org+name=unicef</code></td>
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
      <td>population+f&gt;20000</td>
    </tr>
    <tr>
      <td><b><code>&gt;=</code></b></td>
      <td>The content of the column is numerically or lexically great than or equal to the value provided.</td>
      <td>contact+name&gt;=m</td>
    </tr>
    <tr>
      <td><b><code>~</code></b></td>
      <td>The content of the column matches the [regular expression](https://docs.python.org/2/howto/regex.html) provided.</td>
      <td><code>activity.name~vaccination</code></td>
    </tr>
    <tr>
      <td><b><code>!~</code></b></td>
      <td>The content of the column does <em>not</em> match the regular expression provided.</td>
      <td><code>status!~^(planned|completed)$</code></td>
    </tr>
  </tbody>
</table>

## Notes

* Matching is always case-insensitive: <code>org=UNICEF</code> and <code>org=unicef</code> will match the same rows.
* The leading <code>#</code> is optional in the tag pattern: <code>org=red cross</code> and <code>#org=red cross</code> will match the same rows.
* Strings are always complete matches; [regular expressions](https://docs.python.org/2/howto/regex.html) can match just part of the content (use <code>^</code> and <code>$</code> to constrain to a full match).
* Leading and trailing whitespace is always removed, and remaining whitespace, normalised, before matching.