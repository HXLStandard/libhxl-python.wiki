This section contains a series of [[libhxl-python|Home]] **recipes** &mdash; simple ways to use the [[command-line tools]] together to accomplish common information-management tasks on datasets encoded using the [HXL standard](http://hxlstandard.org).

These recipes work for _any kind of HXL data,_ even data that uses tags [outside the core standard](http://hxlstandard.org/standard/proposed-tags/). That means that you can use them, and the library and tools, even if the HXL standard doesn't current have tags for the kinds of data you're working with.

* [[Privacy recipes]] &mdash; transforming data to reduce or eliminate personally-identifiable information.
* [[Reporting recipes]] &mdash; extracting intelligence from data, or alerting when things change.
* [[Quality-assurance recipes]] &mdash; automatically finding potential errors in data.
* [[Interoperability recipes]] &mdash; transforming data to work better with other data.

## Finding data

To try these recipes, you can add HXL hashtags to your own datasets, or download some of the HXL datasets available in the [Humanitarian Data Exchange](https://data.hdx.rwlabs.org/dataset?tags=hxl) or the [HXL showcase](http://demo.hxlstandard.org).

## General tips and tricks

_TODO_

### The command pipeline

_TODO_

### Using shell scripts (batch files)

_TODO_

### Automating actions with cron jobs

_TODO_

### Building simple public-data APIs

_TODO_

### Processing online data

Since all of the [[command-line tools]] can read data from standard input, you can process data live from an online source by using a utility like [wget](https://www.gnu.org/software/wget/) or [cURL](http://curl.haxx.se/), both of which you may find pre-installed on Unix-like systems such as Linux or MacOS (you can also download them for Windows).

For example, the following pipeline will read an online HXL file and pass it directly to [[hxlcount (command)]] to filter rows for a specific ADM1, then to [[hxlcount (command)]] to produce a summary:

```
wget -q -O - http://example.org/hxl/3w-data.csv | \
  hxlfilter -f adm1_id=010203 | \
  hxlcount -t org,sector
```

Using _cURL_, you could also upload the result back to an HTTP server (if it accepts uploads), allowing you to create complex online data transforms with a couple of lines of shell script.

#### Tricks for Google Sheets

_TODO_