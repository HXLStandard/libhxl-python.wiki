This module contains a collection of composable **filter classes** for cleaning, transforming, and validating HXL-encoded datasets.

The following classes are **composable filters:** you can line up instances of them in any order to simple or complex operations on HXL datasets:

* [[hxl.filters.hxlcount (module)]] &mdash; aggregate a HXL dataset to produce higher-level statistics, including counts, sums, averages, and minimum/maximum values. See also [[hxlcount (command)]].
* [[hxl.filters.hxlcut (module)]] &mdash; selectively remove columns from a HXL dataset, for example, to remove personally-identifiable or irrelevant information. See also [[hxlcut (command)]].
* [[hxl.filters.hxlfilter (module)]] &mdash; selectively remove rows from a HXL dataset, for example, to include only information for a single sector or region. See also [[hxlfilter (command)]].
* [[hxl.filters.hxlmerge (module)]] &mdash; look up information in one HXL dataset and add it to another, using shared keys. See also [[hxlmerge (command)]].
* [[hxl.filters.hxlrename (module)]] &mdash; change the hashtag on a column in a HXL dataset. See also [[hxlrename (command)]].

The following classes are **sinks:** they can consume data from a HXL filter pipeline, but do not themselves produce HXL output:

* [[hxl.filters.hxl2geojson (module)]] &mdash; produce a [GeoJSON](http://geojson.org/) layer, suitable for interactive Web mapping, from a HXL dataset containing #lat_deg and #lon_deg tags. See also [[hxl2geojson (command)]].
* [[hxl.filters.hxlbounds (module)]] &mdash; report rows in a HXL dataset where the values of the #lat_deg and #lon_deg tags fall outside a supplied GeoJSON boundary, to validate location data. See also [[hxlbounds (command)]].
* [[hxl.filters.hxlvalidate (module)]] &mdash; validate a HXL dataset against a [[HXL-encoded schema|HXL schemas]] and report any rows which fail the validation tests. See also [[hxlvalidate (command)]].
