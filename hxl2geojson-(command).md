The **hxl2geojson** command converts a HXL dataset to a GeoJSON layer containing point data.  This layer is suitable for displaying with web-mapping libraries such as [Leaflet](http://leafletjs.com/).

The utility ignores any rows that do not contain latitude/longitude information (#lat_deg and #lon_deg).

## Usage

```
usage: hxl2geojson [-h] [infile] [outfile]

Convert a HXL dataset to GeoJSON points.

positional arguments:
  infile      HXL file to read (if omitted, use standard input).
  outfile     HXL file to write (if omitted, use standard output).

optional arguments:
  -h, --help  show this help message and exit
```

## Examples

Create a GeoJSON layer for all rows in a dataset:

```
hxl2geojson my-data.csv map-layer.json
```

Use the [[hxlfilter|hxlfilter (command)]] utility in a processing pipeline to map only the data rows where the sector is "WASH":

```
hxlfilter -f sector=WASH | hxl2geojson > map-layer.json
```

## Output

The input adds an geography-related tags as feature attributes. The following is a short sample (for only two rows of data).

```
{"type": "FeatureCollection",
 "features": [
   {
    "geometry": {
     "type": "Point", 
     "coordinates": [
      -10.853673, 
      6.488652
     ]
    }, 
    "type": "Feature", 
    "properties": {
     "#country": "Liberia", 
     "#loctype": "1 Public Clinic", 
     "#adm2": "Dewoin", 
     "#adm1": "Bomi", 
     "#loc": "Bonjeh clinic"
    }
   },
   {
    "geometry": {
     "type": "Point", 
     "coordinates": [
      -10.8532, 
      6.53735
     ]
    }, 
    "type": "Feature", 
    "properties": {
     "#country": "Liberia", 
     "#loctype": "1 Public Clinic", 
     "#adm2": "Dewoin", 
     "#adm1": "Bomi", 
     "#loc": "Jenneh #3 clinic"
    }
   }
  ]
}
```
