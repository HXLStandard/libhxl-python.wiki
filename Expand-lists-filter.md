The **expand lists filter** expands an in-cell list in a dataset by repeating the rest of the row for each value in the list (the examples below will make this clearer).

The filter has three basic arguments:

Argument | Required?| Description | Example
-- | -- | -- | --
Tag patterns | No | The [[Tag pattern\|Tag patterns]] matching the columns with lists to expand (if omitted, will select every column with a _+list_ attribute) | #sector+cluster+list, #org+list
Separator | No | The string separating list items in the cell value (defaults to "\|") | ,
Queries | No | [[Row queries]] to limit the rows where the filter will expand lists

There are three ways to invoke the filter:

* the command-line script _hxlexpand_
* the dataset helper method _hxl.model.Dataset.expand_lists()_
* the filter class _hxl.filters.ExpandListsFilter_

## Command-line script

TODO

## Helper method

TODO

## Class

TODO
