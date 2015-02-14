The **hxlclean** [[command-line tool|command-line tools]] creates a normalised version of a HXL dataset:

* It removes any columns that don't have [HXL hashtags](http://hxlstandard.org/standard/dictionary/).
* It optionally strips out all text headers before the HXL hashtags.
* It expands any use of [compact disaggregated syntax](http://hxlstandard.org/standard/tagging/#conventions.compact).
* It optionally normalises whitespace for the whole dataset or for specific columns.
* It optionally converts values to uppercase or lowercase based on HXL hashtags (must be encoded in UTF-8 or ASCII).
* It optionally tries to normalise dates to the standard ISO 8601 format YYYY-MM-DD based on HXL hashtags (specific tags, or any tag ending in "_date").
* It optionally tries to normalise numbers (specific tags, or any tag ending in "_num").

This command is especially useful for converting time-series or demographically-disaggregated data into a format that's easier to analyse, visualise, or load into a database. It's also a useful tool for seeing the logical structure of a HXL dataset and for general data cleaning.

## Usage

```
usage: hxlclean [-h] [-W] [-w tag,tag...] [-u tag,tag...] [-l tag,tag...] [-D]
                [-d tag,tag...] [-N] [-n tag,tag...] [-r]
                [infile] [outfile]

Clean data in a HXL file.

positional arguments:
  infile                HXL file to read (if omitted, use standard input).
  outfile               HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help            show this help message and exit
  -W, --whitespace-all  Normalise whitespace in all columns
  -w tag,tag..., --whitespace tag,tag...
                        Comma-separated list of tags for normalised
                        whitespace.
  -u tag,tag..., --upper tag,tag...
                        Comma-separated list of tags to convert to uppercase.
  -l tag,tag..., --lower tag,tag...
                        Comma-separated list of tags to convert to lowercase.
  -D, --date-all        Normalise all dates.
  -d tag,tag..., --date tag,tag...
                        Comma-separated list of tags for date normalisation.
  -N, --number-all      Normalise all numbers.
  -n tag,tag..., --number tag,tag...
                        Comma-separated list of tags for number normalisation.
  -r, --remove-headers  Remove text header row above HXL hashtags
```

## Whitespace normalisation

Whitespace normalisation involves two steps:

* Removing any leading or trailing space in the field.
* Replacing any internal sequences of whitespace (including spaces, tabs, newlines, etc.) with a single space.

So, for example, the command would replace the string "    New  Guinea  " with "New Guinea". Normalisation occurs only if you use the -w or -W option.

## Character case normalisation

For conversion to uppercase or lowercase using the ``-l``, ``-u``, ``-L``, and ``-U`` options, _hxlnorm_ assumes that the input data is encoded using the UTF-8 encoding of Unicode. This will not matter if your dataset includes only unaccented Roman characters (sometimes called "ASCII"), but it will affect datasets with non-Roman alphabets or accented Roman characters.  For example, if "Chocó" appears in your dataset, it will not be converted correctly to "CHOCÓ" if your dataset isn't encoded with UTF-8.

## Number normalisation

The ``-n`` or ``--number`` option normalises numbers under specific tags, while the ``-N`` or ``--number-all`` option normalises numbers under all tags ending with "_num". In both cases, normalisation applies only if the value contains at least one digit (0&ndash;9), and consists of the following steps:

1. Remove all characters from the value except for a leading "-", 0&ndash;9, and ".".  That includes commas used to separate thousands.
2. Remove any leading zeros.
3. Remove any trailing zeros _if there is a decimal portion._
4. Remove the final "." if there are no digits left after the decimal.

So, for example, "010000.00", "10,000", and "+10,000.00" all become "10000". "-1.25000" becomes "-1.25".

## Date normalisation

The ``-d`` or ``--date`` option normalises dates under specific tags, while the ``-D`` or ``--date-all`` option normalises dates under all tags ending with "_date".  The resulting date is always in the ISO 8601 format YYYY-MM-DD, e.g. "2015-03-31" for March 31, 2015.

_hxlclean_ uses the current date and computer locale to attempt to fill in missing parts of a date or to puzzle out different formats.  For example, it will expand "31 Mar" to "2015-03-31" if the cleanup is run in 2015.  In some cases, there will be ambiguity: for example, "3/31/15" is clearly meant to represent "2015-03-31", but "3/4/15" could represent either "2015-03-04" or "2015-04-03". As a result, this option should be used with care, and it is not a substitute for putting clear date information in a dataset at initial creation.

## Examples

(See [[Cleanup recipes]] for additional examples.)

Starting dataset:

<table>
  <tr>
    <th>District</th>
    <th>Females under 5</th>
    <th>Females 6-17</th>
    <th>Females 18 and over</th>
    <th>Males under 5</th>
    <th>Males 6-17</th>
    <th>Males 18 and over</th>
  </tr>
  <tr>
    <th>#adm1</th>
    <th>#agesex + #people_num</th>
    <th>#agesex + #people_num</th>
    <th>#agesex + #people_num</th>
    <th>#agesex + #people_num</th>
    <th>#agesex + #people_num</th>
    <th>#agesex + #people_num</th>
  </tr>
  <tr>
    <td>Coast</td>
    <td>50000</td>
    <td>450000</td>
    <td>515000</td>
    <td>48000</td>
    <td>435000</td>
    <td>508000</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>12000</td>
    <td>95000</td>
    <td>118000</td>
    <td>11500</td>
    <td>92000</td>
    <td>498000</td>
  </tr>
</table>

### Example 1: default normalisation:

```
hxlclean my-data.csv
```

<table>
  <tr>
    <th>District</th>
    <th>Agesex</th>
    <th>People</th>
  </tr>
  <tr>
    <th>#adm1</th>
    <th>#agesex</th>
    <th>#people_num</th>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Females under 5</td>
    <td>50000</td>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Females 6-17</td>
    <td>450000</td>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Females 18 and over</td>
    <td>515000</td>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Males under 5</td>
    <td>48000</td>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Males 6-17</td>
    <td>435000</td>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Males 18 and over</td>
    <td>508000</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Females under 5</td>
    <td>12000</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Females 6-17</td>
    <td>95000</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Females 18 and over</td>
    <td>118000</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Males under 5</td>
    <td>11500</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Males 6-17</td>
    <td>92000</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Males 18 and over</td>
    <td>498000</td>
  </tr>
</table>

### Example 2: dropping headers

Only the original headers not involved in [compact disaggregation](http://hxlstandard.org/standard/tagging/#conventions.compact) are preserved (in this case, just "District"); the others are constructed from the tags. If you wish to omit the headers, use the ``-r`` (or ``--remove-headers``) option:

```
hxlclean --remove-headers my-data.csv
```

<table>
  <tr>
    <th>#adm1</th>
    <th>#agesex</th>
    <th>#people_num</th>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Females under 5</td>
    <td>50000</td>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Females 6-17</td>
    <td>450000</td>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Females 18 and over</td>
    <td>515000</td>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Males under 5</td>
    <td>48000</td>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Males 6-17</td>
    <td>435000</td>
  </tr>
  <tr>
    <td>Coast</td>
    <td>Males 18 and over</td>
    <td>508000</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Females under 5</td>
    <td>12000</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Females 6-17</td>
    <td>95000</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Females 18 and over</td>
    <td>118000</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Males under 5</td>
    <td>11500</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Males 6-17</td>
    <td>92000</td>
  </tr>
  <tr>
    <td>Mountains</td>
    <td>Males 18 and over</td>
    <td>498000</td>
  </tr>
</table>