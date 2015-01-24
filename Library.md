The **HXL Python library** ([[libhxl-python|Home]]) consists of four Python modules that you can import into your own Python programs to make it easier for you to load, validate, analyse, or transform <a href="http://hxlstandard.org">HXL</a> datasets.  If you are not a computer programmer, you should use the [[command-line tools]], which provide much of the same functionality without requiring specialised software-development skills. Even if you are a coder, you may find that the command-line tools let you accomplish many basic tasks with only a couple of lines of shell script.

However, if you are developing a larger Python-based application, or writing extensions for existing Python applications like [CKAN](http://ckan.org/), [GeoNode](http://geonode.org/), or [pandas](http://pandas.pydata.org/), then these library modules will help you add HXL support:

<table>
  <tr>
    <th>[[hxl.model|hxl.model (module)]]</th>
    <td>a simple object-oriented data model for HXL (supports both in-memory and streaming processing).</td>
  </tr>
  <tr>
    <th>[[hxl.parser|hxl.parser (module)]]</th>
    <td>Read HXL data from an input stream and transform it into the internal data model.</td>
  </tr>
  <tr>
    <th>[[hxl.schema|hxl.schema (module)]]</th>
    <td>Validate HXL data against a user-contributed schema (also in HXL format).  Includes both a schema data model and I/O support.</td>
  </tr>
  <tr>
    <th>[[hxl.taxonomy|hxl.taxonomy (module)]]</th>
    <td>Load HXL-encoded taxonomies and testing data against them.</td>
  </tr>
  <tr>
    <th>[[hxl.filters|hxl.filters (module)]]</th>
    <td>Perform advanced operations on a stream of HXL data, as with the [[command-line tools]].</td>
  </tr>
</table>
