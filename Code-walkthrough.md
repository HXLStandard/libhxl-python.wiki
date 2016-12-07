This is a high-level walkthrough of the [libhxl-python](https://github.com/HXLStandard/libhxl-python/) code base, to help new contributors find their way around. For library _users_ (rather than contributors), a [high-level introduction](https://github.com/HXLStandard/libhxl-python/tree/master/README.md) and detailed [API documentation](http://hxlstandard.github.io/libhxl-python/) are also available. 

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

TODO

### [``hxl/__init__.py``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl/__init__.py)

TODO

### [``hxl/model.py``](https://github.com/HXLStandard/libhxl-python/tree/master/hxl/model.py)

TODO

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