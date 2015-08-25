The _hxlreplace_ command-line script and the _replace_text()_ filter can both use **replacement maps** to automate large numbers of changes to a dataset.

Command-line usage:

```
$ hxlreplace -m replacement-map.csv original-data.csv
```

Python usage:

```
import hxl
map = hxl.data('replacement-map.csv', True)
source = hxl.data('original-data.csv', True).replace_data_map(map)
```

## Basic replacement maps

A simple replacement map looks like this:

<table>
  <thead>
    <tr>
      <th>#x_pattern</th>
      <th>#x_substitution</th>
      <th>#x_tag</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Gunea</td>
      <td>Guinea</td>
      <td>#adm1</td>
    </tr>
    <tr>
      <td>Guina</td>
      <td>Guinea</td>
      <td>#adm1</td>
    </tr>
    <tr>
      <td>Water & Sanitation</td>
      <td>WASH</td>
      <td>#sector</td>
    </tr>
    <tr>
      <td>OMS</td>
      <td>WHO</td>
      <td>#org</td>
    </tr>
  </tbody>
</table>

You can use replacement maps to correct common spelling mistakes (like "Guina"), standardise terminology ("WASH"), or even convert languages ("WHO" instead of "OMS").  libhxl can handle replacement tables with thousands of rows, so this is a very effective way to capture common corrections and then repeat them every time someone sends you a new dataset.

* The original (``#x_pattern``) text is always case- and whitespace-insensitive.  That means that if you type "wash" as the pattern, "Wash", "WASH", "  WASH", and "  wash" will all be replaced.
* The new value (``#x_substition``) will always appear as provided.
* Replacements will take place only in the columns with the [[tag pattern(s)|tag patterns]] (``#x_tag``) specified.
* If you leave out ``#x_tag`` (or leave it blank), the replacement will take place in _all_ columns.

## Regular expressions

For advanced cases, replacement maps also support [regular expressions](https://docs.python.org/2/howto/regex.html).  To indicate that a pattern is a regular expression rather than literal text, you add a column with the ``#x_regex`` tag, and then put a _truthy_ value (like "1" or "True") in any row that uses a regular expression, like this:

<table>
  <thead>
    <tr>
      <th>#x_pattern</th>
      <th>#x_substitution</th>
      <th>#x_tag</th>
      <th>#x_regex</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>^Gu.?n.?a$</td>
      <td>Guinea</td>
      <td>#adm1</td>
      <td>True</td>
    </tr>
    <tr>
      <td>Water & Sanitation</td>
      <td>WASH</td>
      <td>#sector</td>
      <td></td>
    </tr>
    <tr>
      <td>OMS</td>
      <td>WHO</td>
      <td>#org</td>
      <td></td>
    </tr>
  </tbody>
</table>

Note the following for regular expressions:

* The regular expression (``#x_pattern``) does not need to match the whole value. If you want to make sure that it matches the whole value, use ``^`` at the start, and ``$`` at the end.
* The replacement (``#x_substitution``) can contain references to groups from the regular expression, like ``\1``.

## Summary of special tags

* **```#x_pattern```** &mdash; the literal text or regular expression to replace
* **```#x_substitution```** &mdash; the replacement text.
* **```#x_tag```** &mdash; one or more HXL [[tag patterns]] to select the columns where replacement will take place (if not provided, replace text in all columns).
* **```#x_regex```** &mdash; if _truthy_ (e.g. ``1`` or ``True``), then ``#x_pattern`` is a [regular expression](https://docs.python.org/2/howto/regex.html), and ``#x_substitution`` can make references to matching groups in the regular expression (e.g. ``\3``).

