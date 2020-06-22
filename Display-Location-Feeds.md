## Brief description

Feeds of geospatially enabled content (content that has [Display Location](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Display-Location) field).

***

## Detailed description
The feeds URL path is "/data/geo". Example https://awe-white.govcms.gov.au/data/geo

It will display the title, url, description and point latitude and longitude of content that has display location field.

The feeds can be parameterised to return specific content type(s) only.
E.g.
* https://awe-white.govcms.gov.au/data/geo?type[]=project to return project feeds only
* https://awe-white.govcms.gov.au/data/geo?type[]=case_study&type[]=resource to return case study and resource only

Content that has [Display Location](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Display-Location) field
* Case Study (case_study)
* Event (govcms_event)
* Project (project)
* Resource (resource)
* Report (report)
* Report Content (report_content)

This field can be used in [Leaflet Map](https://github.com/envris/White-Label-Help-Wiki/wiki/Component:-Leaflet-Map## ) component (GeoFeed URL). It will display the maps will all the point location included in the feeds.

***

## Technical description

Views to display the feeds: Feed Locations
* machine name: feed_locations
* data type: json
* views type: REST Export (RESTful Web Services module)


