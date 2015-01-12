This module contains a collection of composable **filter classes** for cleaning, transforming, and validating HXL-encoded datasets.

## Submodules

The following submodules contain classes that are **composable filters:** you can line up instances of them in any order to simple or complex operations on HXL datasets:

* [[hxl.filters.hxlcount (module)]] &mdash; aggregate a HXL dataset to produce higher-level statistics, including counts, sums, averages, and minimum/maximum values. See also [[hxlcount (command)]].
* [[hxl.filters.hxlcut (module)]] &mdash; selectively remove columns from a HXL dataset, for example, to remove personally-identifiable or irrelevant information. See also [[hxlcut (command)]].
* [[hxl.filters.hxlfilter (module)]] &mdash; selectively remove rows from a HXL dataset, for example, to include only information for a single sector or region. See also [[hxlfilter (command)]].
* [[hxl.filters.hxlmerge (module)]] &mdash; look up information in one HXL dataset and add it to another, using shared keys. See also [[hxlmerge (command)]].
* [[hxl.filters.hxlnorm (module)]] &mdash; normalise the contents of a HXL dataset, optionally changing whitespace, character case, etc.  See also [[hxlnorm (command)]].
* [[hxl.filters.hxlrename (module)]] &mdash; change the hashtag on a column in a HXL dataset. See also [[hxlrename (command)]].

The following submodules contain classes that are **sinks:** they can consume data from a HXL filter pipeline, but do not themselves produce HXL output:

* [[hxl.filters.hxl2geojson (module)]] &mdash; produce a [GeoJSON](http://geojson.org/) layer, suitable for interactive Web mapping, from a HXL dataset containing #lat_deg and #lon_deg tags. See also [[hxl2geojson (command)]].
* [[hxl.filters.hxlbounds (module)]] &mdash; report rows in a HXL dataset where the values of the #lat_deg and #lon_deg tags fall outside a supplied GeoJSON boundary, to validate location data. See also [[hxlbounds (command)]].
* [[hxl.filters.hxlvalidate (module)]] &mdash; validate a HXL dataset against a [[HXL-encoded schema|HXL schemas]] and report any rows which fail the validation tests. See also [[hxlvalidate (command)]].

## Using the filters

First, create a [[HXLReader|hxl.parser (module)]] class as you normally would for reading a HXL dataset:

```
source = HXLReader(open('my-dataset.csv', 'r'))
```

Next, create a filter that uses that reads from that source:

```
filter_source = HXLFilterFilter(source, filters=[('#adm1', operator.eq, 'Coast')]) 
```

To print out the filtered data, you use the [[writeHXL()|hxl.parser (module)]] function, as usual:

```
writeHXL(sys.stdout, filter_source)
```

Instead of displaying the output, however, you could use the previous filter as input to _another_ filter, and then print out the results of both filters:

```
count_source = HXLCountFilter(filter_source, tags=['#org', '#sector'])
writeHXL(sys.stdout, count_source)
```

This approach, used within your Python application is similar to using a [[command pipeline|HXL cookbook#21-the-command-pipeline]] from a shell, but it is much more efficient because it doesn't require multiple threads or processes, and doesn't deserialise and reserialise the HXL data between each step. You can combine a large number of filters this way to carry out complex operations on streaming HXL data, in most cases, with minimal memory requirements.