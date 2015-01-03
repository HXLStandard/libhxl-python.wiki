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

The first way to normalise whitespace is with the ``-W`` or ``--whitespace-all`` option, which applies to every field in the dataset:

```
hxlnorm -W <dataset-in.csv >dataset-out.csv
```

Sometimes, however, you'll want to be more selective, and normalise only specific columns. In that case, you use the ``-w`` or ``--whitespace`` option followed by a comma-separate list of HXL tags:

```
hxlnorm --whitespace sector,org,adm1 \
  <dataset-in.csv >dataset-out.csv
```

In this example, _hxlnorm_ will normalise whitespace only in columns with the #sector, #org, or #adm1 tags.  In either case, sorting and analysis become much simpler when &ldquo;<code>Coastal&#x02423;region</code>&rdquo; and &ldquo;<code>Coastal&#x02423;&#x02423;&#x02423;region</code>&rdquo; no longer sort as different values.

### C.2. Normalise codes

**Problem:** your dataset contains codes or standard terms for sorting, but they've been entered inconsistently, e.g. "Hospital" and "HOspital".

**Recipe:** use [[hxlnorm (command)]] to normalise both whitespace and character case for the columns affected.

For example, if your dataset has a "Cluster or sector" column (tagged #sector), you can both normalise the whitespace _and_ convert everything to uppercase, so that "&#x02423;fOod&#x02423;&#x02423;Security", "food security", and "FOOD Security" all end up as "food security" and sort together for analysis, graphs, etc:

```
hxlnorm --whitespace sector --lower sector \
  <dataset-in.csv >dataset-out.csv
```

### C.3. Reformat dates

**Problem:** users have entered dates inconsistently in a dataset, and they're difficult to sort or analyse.

**Recipe:** use [[hxlnorm (command)]] to attempt to normalise the dates.

_hxlnorm_ has a ``--date`` (or ``-d``) option that will **attempt** to parse dates and normalise them to the form YYYY-MM-DD:

```
hxlnorm --date period_date <dataset-in.csv >dataset-out.csv
```

This command will take dates like "March 31, 2015", "03-31-15", "31/03/2015", etc, and normalise them all to ISO 8601 standard format "2015-03-31."

It is important to note, though, that you should still review the output carefully. The command will attempt to use your local computer's language/locale and time to make the best guesses possible, and will fill in a missing month or year, but sometimes it simply will be unable to guess: for example, "3/4/15" might mean "2014-03-04" (4 March) or "2014-04-03" (3 April). _hxlnorm_ will take its best guess based on your locale, but the only way to be certain about dates is to encourage people to enter them unambiguously in the first place, and it's **strongly recommended** always to use the international standard ISO 8601 format.
