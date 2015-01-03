The **hxlnorm** [[command-line tool|command-line tools]] creates a normalised version of a HXL dataset:

* It removes any columns that don't have [HXL hashtags](http://hxlstandard.org/standard/dictionary/).
* It strips out all headers before the HXL hashtags (there is an option to preserve the last one before the hashtags).
* It expands any use of [compact disaggregated syntax](http://hxlstandard.org/standard/tagging/#conventions.compact).
* It optionally normalises whitespace for the whole dataset or for specific columns.
* It optionally converts values to uppercase or lowercase based on HXL hashtags (must be encoded in UTF-8 or ASCII).
* It optionally tries to normalise dates to the standard ISO 8601 format YYYY-MM-DD based on HXL hashtags.
* It optionally tries to normalise numbers.

This command is especially useful for converting time-series or demographically-disaggregated data into a format that's easier to analyse, visualise, or load into a database. It's also a useful tool for seeing the logical structure of a HXL dataset.

## Usage

```
usage: hxlnorm [-h] [-W] [-w tag,tag...] [-u tag,tag...] [-l tag,tag...]
               [-d tag,tag...] [-n tag,tag...] [-H]
               [infile] [outfile]

Normalize a HXL file.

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
  -d tag,tag..., --date tag,tag...
                        Comma-separated list of tags for date normalisation.
  -n tag,tag..., --number tag,tag...
                        Comma-separated list of tags for number normalisation.
  -H, --headers         Preserve text header row above HXL hashtags
```

## Whitespace normalisation

Whitespace normalisation involves two steps:

* Removing any leading or trailing space in the field.
* Replacing any internal sequences of whitespace (including spaces, tabs, newlines, etc.) with a single space.

So, for example, the command would replace the string "    New  Guinea  " with "New Guinea". Normalisation occurs only if you use the -w or -W option.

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
hxlnorm my-data.csv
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

### Example 2: preserving headers

Only the original headers not involved in [compact disaggregation](http://hxlstandard.org/standard/tagging/#conventions.compact) are preserved (in this case, just "District"); the others are constructed from the tags.

```
hxlnorm -H my-data.csv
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