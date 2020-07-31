## Brief description

The Leaflet Map component is used to display interactive map using [Leaflet JS Library](https://leafletjs.com/). These maps are intended for illustrative purposes, showing a region or set of locations. For geospatial data visualisations, please use the [embedded map](https://github.com/envris/White-Label-Help-Wiki/wiki/Media:-Embedded-Map) media entity. 

***

## Detailed description

To add "Leaflet Map" component to a page, choose "Add Leaflet Map" from the "Components" field and then fill the details:
* [Title](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component---Title): Used in the back-end only and to generate anchor links
* [Heading](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component---Heading): Displays a H2 above the component content - optional.
* [Caption](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component---Caption): The caption text that will appear under the map.
* [Geo-json URL](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component---Geo-json-URL): GeoJSON data URL - use this when your geoJSON is hosted as a file somewhere.
* [GeoFeed URL](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component---Geo-Feed-URL): GeoJSON feed URL - use this for to display feeds of geoJSON from the website (see [Display Location Feeds](https://github.com/envris/White-Label-Help-Wiki/wiki/Display-Location-Feeds) for more information).
* [Geo-json Input](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component---Geo-json-Input): GeoJSON Data. This field accept text data in GeoJSON format. Go to [https://geojson.org/](https://geojson.org/) and [http://geojson.io/](http://geojson.io/) for more information and examples of how to use geoJSON. This field is recommended for simple illustrative maps.
* [Map bounds](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component---Map-bounds): This field allows users to select “Australia” or a state/territory and have the map display that area. If left blank, the map will zoom to the extent of the data.

***

## Technical description

Paragraph machine name: leaflet_map

### Fields
As listed above.