When you install libhxl-python, the following commands are available from your regular command line (e.g. the Linux shell prompt). Most of the commands accept HXL datasets on standard input and write them to standard output, so you can combine them in a processing pipeline, like this:

    hxlfilter -f adm1=Conakry my-data.csv | hxlbounds -b conakry-bounds.json

To get a reminder of any command's usage, provide the "-h" option, e.g.

    hxlvalidate -h

## HXL commands

* [[hxl2geojson]] &mdash; create a GeoJSON layer from a HXL dataset containing lat/lon columns (e.g. for showing on a web map).
* [[hxlbounds]] &mdash; test whether locations in a HXL dataset appear within a boundary shape (e.g. are they all in the expected country?).
* [[hxlcut]] &mdash; create a new version of a HXL dataset with some columns removed (e.g. to strip personally-identifiable information).
* [[hxlnorm]] &mdash; create a new version of a HXL dataset which is fully normalised (untagged columns and extra headers removed, all compact-disaggegated data expanded).
* [[hxlfilter]] &mdash; create a new version of a HXL dataset with some rows removed (e.g. those not matching a specific sector or organisation).
* [[hxlvalidate]] &mdash; validate a HXL dataset against the default HXL schema or a customised one, and get a list of warnings and errors.