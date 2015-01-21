The **HXL Python library** ([[libhxl-python|Home]]) consists of four Python modules that you can import into your own Python programs to make it easier for you to load, validate, analyse, or transform <a href="http://hxlstandard.org">HXL</a> datasets.  If you are not a computer programmer, you should use the [[command-line tools]], which provide much of the same functionality without requiring specialised software-development skills. Even if you are a coder, you may find that the command-line tools let you accomplish many basic tasks with only a couple of lines of shell script.

However, if you are developing a larger Python-based application, or writing extensions for existing Python applications like [CKAN](http://ckan.org/), [GeoNode](http://geonode.org/), or [pandas](http://pandas.pydata.org/), then these library modules will help you add HXL support:

* [[hxl.model (module)]] &mdash; a simple object-oriented data model for HXL (supports both in-memory and streaming processing).
* [[hxl.parser (module)]] &mdash; support for reading HXL data from an input stream and transforming it into the internal data model.
* [[hxl.schema (module)]] &mdash; support for validating HXL data against a user-contributed schema (also in HXL format).  Includes both a schema data model and I/O support.
* [[hxl.taxonomy (module)]] &mdash; support for loading HXL-encoded taxonomies and testing data against them.
* [[hxl.filters (module)]] &mdash; submodules supporting each of the [[command-line tools]], directly callable from a Python program. 
