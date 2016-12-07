This is a high-level walkthrough of the [libhxl-python](https://github.com/HXLStandard/libhxl-python/) code base, to help new contributors find their way around. For library _users_ (rather than contributors), a [high-level introduction](https://github.com/HXLStandard/libhxl-python/tree/master/README.md), a [[coding quick start]], and detailed [API documentation](http://hxlstandard.github.io/libhxl-python/) are also available. 

## Top level

Directories:
* [``hxl/``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl) — root of main library source code.
* [``tests/``](https://github.com/HXLStandard/libhxl-python/tree/master/tests) — PyUnit unit tests and input files (run with ``python setup.py test``).

Files:
* [``CHANGELOG``](https://github.com/HXLStandard/libhxl-python/tree/master/CHANGELOG) — list of feature-level changes for each release in [Gnu Change Log format](https://www.gnu.org/prep/standards/html_node/Change-Logs.html). These changes should be much higher-level than the output of ``git log``, focusing on what users will/should notice between releases. Keep it up to date whenever you add, remove, or change a feature.
* [``MANIFEST.in``](https://github.com/HXLStandard/libhxl-python/tree/master/MANIFEST.in) — a Python [Manifest file](https://docs.python.org/2/distutils/sourcedist.html#the-manifest-in-template), used only to ensure that CSV files (such as the default HXL schema) are included in the distribution. Edit this only if you need to include other types of non-Python files as well.
* [``README.md``](https://github.com/HXLStandard/libhxl-python/tree/master/README.md) — a short overview of the package in Markdown format. Keep this up to date for major changes in usage or installation (even higher level than in the CHANGELOG).
* [``requirements.txt``](https://github.com/HXLStandard/libhxl-python/tree/master/requirements.txt) — list of other python packages required by libhxl-python.
* [``setup.py``](https://github.com/HXLStandard/libhxl-python/tree/master/setup.py) — a standard Python [setup file](https://docs.python.org/2/distutils/setupscript.html) for installing the library, building and uploading distributions, running tests, etc.

## Main library code

The library has three primary modules:

1. Classes in ``hxl.model`` define the _representation_ of HXL data.
2. Classes in ``hxl.filters`` define _operations_ on the data defined by ``hxl.model``.
3. Classes and functions in ``hxl.io`` define how to _load_ and _save_ the data defined by ``hxl.model``.

There are other modules under ``hxl``, but these three are the heart of the library. 

**Design caveat:**

The [``hxl.model.Dataset``](http://hxlstandard.github.io/libhxl-python/hxl.model.Dataset-class.html) class is aware of (some of) the operations in ``hxl.filter``: for example, the ``hxl.model.Dataset.count`` method creates and returns a [``hxl.filters.CountFilter``](http://hxlstandard.github.io/libhxl-python/hxl.filters.CountFilter-class.html) embedding the original dataset. That creates a two-way dependency between ``hxl.model.Dataset`` and ``hxl.filters.CountFilter``, which is usually a bad choice in software design; however, doing so allows libhxl to use the _JQuery_ coding style of chained filters as methods, which is both popular and elegant for the code user. That means that instead of writing

```
AddColumnsFilter(CountFilter(data(url), '#org'), "#country=Malaysia")
```

users can write:

```
hxl.data(url).count('#org').add_columns("#country=Malaysia")
```

Making the library itself less elegant so that users can make their code more elegant is a fair trade-off.

### [``hxl/__init__.py``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl/__init__.py)

This is the top-level file that identifies ``hxl/`` as a Python module. It imports several names to the top-level for convenience, including (most importantly) ``hxl.io.data``, so that someone can load a HXL dataset using simple

    hxl.data('http://example.org/data.csv')

### [``hxl/model.py``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl/model.py)

The [``hxl.model``](http://hxlstandard.github.io/libhxl-python/hxl.model-module.html) module defines the classes that make up the main data model for HXL, independent of filters, I/O, and so on. You always start working with a _dataset,_, then move on to specific _columns_ and _rows_ as needed. There are also classes that let you construct patterns for matching hashtags, and for constructing queries for matching rows.

* [``hxl.model.Dataset``](http://hxlstandard.github.io/libhxl-python/hxl.model.Dataset-class.html) — abstract base class for any HXL dataset, defining the basic operations that are available (``hxl.data(url)`` returns an object implementing this class or a subclass of it). A _dataset_ contains multiple _column_ definitions and _row_ objects.
* [``hxl.model.Column``](http://hxlstandard.github.io/libhxl-python/hxl.model.Column-class.html) — definition of a single _column_ in a _dataset,_ including a text header and a HXL hashtag (possibly with attributes). There is a static method for parsing a HXL hashtag from a string.
* [``hxl.model.Row``](http://hxlstandard.github.io/libhxl-python/hxl.model.Row-class.html) — a row of data in _dataset,_ with references to the _columns_ for convenience, and methods for finding information in the row.
* [``hxl.model.TagPattern``](http://hxlstandard.github.io/libhxl-python/hxl.model.TagPattern-class.html) — a class representing a [[tag pattern|tag patterns]] for matching a _column_ by HXL hashtag. You can use tag pattern objects to search or query columns to find matches, much like a regular expression pattern with text. There are static methods for parsing a single tag pattern or a list of tag patterns from strings.
* [``hxl.model.RowQuery``](http://hxlstandard.github.io/libhxl-python/hxl.model.RowQuery-class.html) — a class representing a [[row query|row queries]] for matching a _row_ based on its contents. You can use row query objects to search or query rows of data, much like a regular expression pattern with text. There are static methods for parsing a single row query or a list of queries from strings, and for matching a list of queries against a _row._

### [``hxl/io.py``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl/io.py)

TODO

### [``hxl/filters.py``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl/filters.py)

TODO

### [``hxl/converters.py``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl/converters.py)

TODO

### [``hxl/validation.py``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl/validation.py)

TODO

### [``hxl/common.py``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl/common.py)

TODO

### [``hxl/py2compat.py``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl/py2compat.py)

TODO

### [``hxl/hxl-default-schema.csv``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl/hxl-default-schema.csv)

TODO

## Unit tests

TODO