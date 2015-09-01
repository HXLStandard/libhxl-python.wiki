This [[filter|Filters]] performs various operations to clean individual values in a HXL dataset:

* Normalise **whitespace** &mdash; remove leading and trailing space, and collapse all internal whitespace (including tabs and newlines) to a single space character, so that <code>"&nbsp;Shelter&nbsp;&nbsp;kits"</code>, <code>"Shelter&nbsp;kits&nbsp;&nbsp;"</code> and <code>"&nbsp;&nbsp;&nbsp;Shelter&nbsp;&nbsp;&nbsp;kits&nbsp;"</code> all become <code>"Shelter&nbsp;kits"</code>.
* Normalise **character case** &mdash; convert values to upper or lower case, so that <code>"wash"</code>, <code>"Wash"</code>, and <code>"WaSh"</code> all become <code>"WASH"</code> (or <code>"wash"</code>).
* Normalise **numbers** &mdash; convert numbers to standard computer format, so that <code>"2,000.00"</code> and <code>"2 000,00"</code> both become <code>"2000.00"</code>.
* Normalise **dates** &mdash; attempt to parse and convert dates in different formats to the ISO 8601 date standard, so that <code>"20 May, 2015"</code>, <code>"5/20/15"</code>, and <code>"20-5-2015"</code> all become <code>"2015-05-20"</code>. (Note that dates are sometimes ambiguous, as in 3/4/15 &mdash; 3 April 2015 or 4 March 2015 &mdash;, so it's important to review the output of this function.)

## Options

For each of the four cleanups &mdash; whitespace, character case, numbers, and dates &mdash; you can specify whether it applies to all columns, or only to columns that match specific tag patterns (like <code>#output+num</code> or <code>#date</code>).  If you do not specify patterns, the filter will attempt to apply the cleanups to all values in the dataset.

## Examples

### Character case and whitespace

**Goal:** in the <code>#status</code> column, standardise all whitespace and convert values to uppercase.

Original dataset:

<table>
  <thead>
    <tr>
      <th>#org</th>
      <th>#adm1</th>
      <th>#status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>UNICEF</td>
      <td>Coast</td>
      <td>in Progress</td>
    </tr>
    <tr>
      <td>Red Cross</td>
      <td>Coast</td>
      <td>&nbsp;&nbsp;IN&nbsp;&nbsp;PRoGRESS</td>
    </tr>
    <tr>
      <td>WHO</td>
      <td>Mountains</td>
      <td>in&nbsp;&nbsp;progress&nbsp;&nbsp;</td>
    </tr>
  </tbody>
</table>

Filtered dataset:

<table>
  <thead>
    <tr>
      <th>#org</th>
      <th>#adm1</th>
      <th>#status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>UNICEF</td>
      <td>Coast</td>
      <td>IN PROGRESS</td>
    </tr>
    <tr>
      <td>Red Cross</td>
      <td>Coast</td>
      <td>IN PROGRESS</td>
    </tr>
    <tr>
      <td>WHO</td>
      <td>Mountains</td>
      <td>IN PROGRESS</td>
    </tr>
  </tbody>
</table>

### Dates

**Goal:** convert all dates to ISO 8601 YYYY-MM-DD format.

Original dataset:

<table>
  <thead>
    <tr>
      <th>#org</th>
      <th>#adm1</th>
      <th>#status</th>
      <th>#date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>UNICEF</td>
      <td>Coast</td>
      <td>in Progress</td>
      <td>15 Jan</td>
    </tr>
    <tr>
      <td>Red Cross</td>
      <td>Coast</td>
      <td>&nbsp;&nbsp;IN&nbsp;&nbsp;PRoGRESS</td>
      <td>13-2-15</td>
    </tr>
    <tr>
      <td>WHO</td>
      <td>Mountains</td>
      <td>in&nbsp;&nbsp;progress&nbsp;&nbsp;</td>
      <td>2/17/2015</td>
    </tr>
  </tbody>
</table>

Filtered dataset:

<table>
  <thead>
    <tr>
      <th>#org</th>
      <th>#adm1</th>
      <th>#status</th>
      <th>#date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>UNICEF</td>
      <td>Coast</td>
      <td>in Progress</td>
      <td>2015-01-15</td>
    </tr>
    <tr>
      <td>Red Cross</td>
      <td>Coast</td>
      <td>&nbsp;&nbsp;IN&nbsp;&nbsp;PRoGRESS</td>
      <td>2015-02-13</td>
    </tr>
    <tr>
      <td>WHO</td>
      <td>Mountains</td>
      <td>in&nbsp;&nbsp;progress&nbsp;&nbsp;</td>
      <td>2015-02-17</td>
    </tr>
  </tbody>
</table>

The Python library will try very hard to make sense of different date formats and partial dates (filling in the current year when missing, etc.).  Some cases, however, are ambiguous: "1/2/15" would normally mean 1 February 2015 in Europe and Canada, but 2 January 2015 in the United States. In these cases, libhxl will use the current locale of your computer, which may or may not give an accurate result.  You should _always_ review any cleaned dates in a dataset.

## Usage

### From the command line

From the command line, use the _hxlclean_ program (``hxlclean -h`` for help):

```
hxlclean -w status -u status
```

### From a Python program

Inside a Python program, use the _[clean_data](http://hxlstandard.github.io/libhxl-python/hxl.model.Dataset-class.html#clean_data)_ method:

```
hxl.data(url).clean_data(whitespace='status', upper='status')
```

You can also include lists of tag patterns:

```
hxl.data(url).clean_data(whitespace=['status', 'sector'], upper='status')
```

## HXL Proxy

From the [HXL Proxy](http://proxy.hxlstandard.org), choose the "Clean data" filter type.  Note that the proxy does not have an option to apply the filters to all values; you must always specify lists of tag patterns:

![Clean data filter form in the HXL Proxy.](http://www.clipular.com/c/6671666993168384.png?k=SOVwGGSSjGf2o1ntpyqQGmRauRM)
