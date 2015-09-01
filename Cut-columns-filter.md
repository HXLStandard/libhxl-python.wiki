**TODO: update to include Python and the HXL Proxy as well.**

The **hxlcut** [[command-line tool|command-line tools]] creates a new copy of a HXL dataset with some of the columns removed. You can use this tool in an batch script to remove columns with personally-identifiable information (such as #email) before each public release of a dataset, for example.

There are two ways to use this command:

1. Provide a **whitelist** of [HXL hashtags](http://hxlstandard.org/standard/dictionary/) for columns to _include_ — only the listed columns will appear in the output.
2. Provide a **blacklist** of HXL hashtags for columns to _exclude_ — everything except the listed columns will appear in the output.

If security is a major concern, the _whitelist_ approach ensures that any new columns you add to your source dataset won't accidentally leak out, because you have to add them to the whitelist explicitly.  If robustness is a major concern, the _blacklist_ approach ensures that any new columns you add to your source dataset won't be omitted from the output.

Note that if there are multiple columns with the same HXL hashtag, this command operates on all of them.

## Usage

```
usage: hxlcut [-h] [-c tag,tag...] [-C tag,tag...] [infile] [outfile]

Cut columns from a HXL dataset.

positional arguments:
  infile                HXL file to read (if omitted, use standard input).
  outfile               HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help            show this help message and exit
  -i tag,tag..., --include tag,tag...
                        Comma-separated list of column tags to include
  -x tag,tag..., --exclude tag,tag...
                        Comma-separated list of column tags to exclude
```

## Examples

Starting dataset:

<table>
  <tr>
    <th>Implementing organisation</th>
    <th>Contact</th>
    <th>Cluster or sector</th>
    <th>District</th>
  </tr>
  <tr>
    <th>#org</th>
    <th>#email</th>
    <th>#sector</th>
    <th>#adm1</th>
  </tr>
  <tr>
    <td>Org1</td>
    <td>marie@org1.example.org</td>
    <td>Health</td>
    <td>Coast</td>
  </tr>
  <tr>
    <td>Org1</td>
    <td>adhmed@org1.example.org</td>
    <td>Education</td>
    <td>Coast</td>
  </tr>
  <tr>
    <td>Org2</td>
    <td>juan@org2.example.org</td>
    <td>Health</td>
    <td>Mountains</td>
  </tr>
</table>

### Example 1: using a whitelist

You want to produce a dataset containing _only_ #sector and #adm1, no matter what additional columns appear:

```
hxlcut --include sector,adm1 MyData.csv
```

Result:

<table>
  <tr>
    <th>#sector</th>
    <th>#adm1</th>
  </tr>
  <tr>
    <td>Health</td>
    <td>Coast</td>
  </tr>
  <tr>
    <td>Education</td>
    <td>Coast</td>
  </tr>
  <tr>
    <td>Health</td>
    <td>Mountains</td>
  </tr>
</table>

### Example 2: using a blacklist

You want to remove the #email column for privacy reasons, but retain any other columns in the source dataset.

```
hxlcut --exclude email MyData.csv
```

Result:

<table>
  <tr>
    <th>#org</th>
    <th>#sector</th>
    <th>#adm1</th>
  </tr>
  <tr>
    <td>Org1</td>
    <td>Health</td>
    <td>Coast</td>
  </tr>
  <tr>
    <td>Org1</td>
    <td>Education</td>
    <td>Coast</td>
  </tr>
  <tr>
    <td>Org2</td>
    <td>Health</td>
    <td>Mountains</td>
  </tr>
</table>
