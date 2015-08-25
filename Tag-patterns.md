Many parts of libhxl (both the Python library and the [[command-line tools]]) use **tag patterns** to select specific columns in a HXL dataset.  Tag patterns are similar to tags, but they allow _excluding_ attributes (with ``-``) as well as including attributes (with ``+``).  Here are some examples:

* **``#adm1+name``** &mdash; match any column tagged with ``#adm1`` that has the attribute ``+name`` (possibly among others).
* **``#adm1-name``** &mdash; match any column tagged with ``#adm1`` that does _not_ have the attribute ``+name`` (though it may have others).
* **``#affected+f-children``** &mdash; match any column tagged with ``#affected`` that has the attribute ``+f`` but does _not_ have the attribute ``+children`` (regardless of what other attributes may appear).

## Examples

<table>
  <thead>
    <tr>
      <th>Tag pattern</th>
      <th>Matches</th>
      <th>Does <em>not</em> match</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>#org+code</td>
      <td>#org+code<br/>#org+code+fts</td>
      <td>#org<br/>#org+name</td>
    </tr>
    <tr>
      <td>#org-code</td>
      <td>#org<br/>#org+name+fr</td>
      <td>#org+code<br/>#org+fts+code</td>
    </tr>
    <tr>
      <td>#sector+cluster-code</td>
      <td>#sector+cluster<br/>#sector+un+cluster</td>
      <td>#sector+code<br/>#sector+un</td>
    </tr>
  </tbody>
</table>