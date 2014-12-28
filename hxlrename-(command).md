The **hxlrename** [[command-line tool|command-line tools]] create a copy of a HXL dataset with one or more of the columns renamed with different tags:

```
hxlrename --rename x_recipients:beneficiaries_num \
  <dataset-in >dataset-out
```

## Usage

```
usage: hxlrename [-h] [-r original_tag:new_tag] [infile] [outfile]

Cut columns from a HXL dataset.

positional arguments:
  infile                HXL file to read (if omitted, use standard input).
  outfile               HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help            show this help message and exit
  -r original_tag:new_tag, --rename original_tag:new_tag
                        Rename an old tag to a new one
```

## Examples

Use [[hxlcount (command)]] to produce a report on the number of activities for an organisation in each administrative-level-one region, then change the output tag _#x_count_num_ to _#x_activities_num_:

```
hxlcount --tags org,adm1 <dataset-in.csv | \
  hxlrename --rename x_count_num:x_activities_num \
  >dataset-out.csv
```
