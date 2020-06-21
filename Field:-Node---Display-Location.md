## Brief description

This location will be displayed on the sidebar as a map and being used on [display location feeds](https://github.com/envris/White-Label-Help-Wiki/wiki/Display-Location-Feeds).

***

## Detailed description

This field can capture both point and polygon location information, to support use for different purposes. If polygon exists, the polygon will be displayed on the content page sidebar. Otherwise, the point will be displayed. The point will also being used on [display location feeds](https://github.com/envris/White-Label-Help-Wiki/wiki/Display-Location-Feeds).

Point coordinate is required field, it can be added in the "Lat Long" field. E.g. -38.13887716726547,146.5411376953125

Polygon data can be added in the "Polygon" field.

***

## Technical description

The "Display Location" field properties:
* Machine name : field_display_location
* Field type : Entity reference revisions (Paragraph: location)
* Limit: 1
