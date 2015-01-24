The **hxl.model.HXLDataProvider** class in [[hxl.model (module)]] is the [abstract base class](https://docs.python.org/2/library/abc.html) for all HDX classes that can provide rows of HXL data. You cannot instantiate this class itself, but it defines basic operations that all HXL data sources share:

* The ability to [iterate](https://docs.python.org/2/library/stdtypes.html#iterator-types) over the object itself to get a sequence of [[HXLRow|hxl.model.HXLRow (class)]] objects containing the HXL data.
* The ability to get a list of [[HXLColumn|hxl.model.HXLColumn (class)]] definitions for the data in the rows.

## Properties

<table>
  <tr>
    <td><code>columns</code></td>
    <td>A list of [[HXLColumn|hxl.model.HXLColumn (class)]] objects with hashtags and other information for the data.</td>
  </tr>
</table>

## Methods

<table>
  <tr>
    <td><code>__iter__()</code></td>
    <td>Return this object as its own [iterator](https://docs.python.org/2/library/stdtypes.html#iterator-types).</td>
  </tr>
  <tr>
    <td><code>next()</code></td>
    <td>Return the next [[HXLRow|hxl.model.HXLRow (class)]] in the dataset.</td>
  </tr>
  <tr>
    <td><code>headers()</code></td>
    <td>Return a list of header strings extracted from the <var>columns</var>.</td>
  </tr>
  <tr>
    <td><code>tags()</code></td>
    <td>Return a list of HXL hashtags extracted from the <var>columns</var>.</td>
  </tr>
  <tr>
    <td><code>displayTags()</code></td>
    <td>Return a list of fully-rendered HXL tags (with language codes) extracted from the <var>columns</var>.</td>
  </tr>
  <tr>
    <td><code>hasHeaders()</code></td>
    <td>Return <code>True</code> if any of the <var>columns</var> has a non-empty <var>headerString</var>.</td>
  </tr>
</table>

