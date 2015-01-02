These recipes are part of the [[HXL cookbook]]. Each recipe describes a general problem related to **data cleanup,** then shows how to use the [[HXL standard|http://hxlstandard.org]] and the [[command-line tools]] to solve the problem.

Normally, you will put these recipes in a [[script or batchfile|HXL cookbook#22-using-shell-scripts-batch-files]] to automate or semi-automate data cleanup.

## Recipes

* [C.1. Fix whitespace](#c1-fix-whitespace)
* [C.2. Normalise codes](#c2-normalise-codes)
* [C.3. Reformat dates](#c3-reformat-dates)

### C.1. Fix whitespace

**Problem:** your dataset sometimes has extra spaces, which makes sorting and analysis difficult.

**Recipe:** use [[hxlnorm (command)]] to normalise whitespace, either for specific columns or for the entire dataset.

(Note: this recipe uses the character "&#x02423;" in examples to represent spaces.)

Whitespace normalisation involves removing all leading and trailing space from a value, and then replacing any internal whitespace sequences with a single space.  That means that any internal formatting (e.g. newlines, indentation) will be lost, so you should not use this process on fields that contain lists, paragraphs, etc.  For example, with whitespace normalisation, the string &ldquo;<code>&#x02423;Food&#x02423;&#x02423;&#x02423;security&#x02423;</code>&rdquo; becomes &ldquo;<code>Food&#x02423;security</code>&rdquo;.

The first way to normalise whitespace is with the ``-W`` option, which applies to every field in the dataset:

```
hxlnorm -W <dataset-in.csv >dataset-out.csv
```

Sometimes, however, you'll want to be more selective, and normalise only specific columns. In that case, you use the ``-w`` option followed by a comma-separate list of HXL tags:

```
hxlnorm -w sector,org,adm1 <dataset-in.csv >dataset-out.csv
```

In this example, _hxlnorm_ will normalise whitespace only in columns with the #sector, #org, or #adm1 tags.  In either case, sorting and analysis become much simpler when &ldquo;<code>Coastal&#x02423;region</code>&rdquo; and &ldquo;<code>Coastal&#x02423;&#x02423;&#x02423;region</code>&rdquo; no longer sort as different values.

### C.2. Normalise codes

_TODO_

### C.3. Reformat dates

_TODO_
