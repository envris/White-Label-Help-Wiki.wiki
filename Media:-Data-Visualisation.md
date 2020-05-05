## Brief description

"Data Visualisation" media type can be used to display graph/data visualisation.

The data source options are: CKAN/Data.gov.au, CSV File/URL, JSON File/URL.

***

## Detailed description

To add new "Data Visualisation" media:
* Go to Content → Media → Add Media → Data Visualisation
* [Name](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Name): Enter the media name.
* [Image](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Image): Upload an image, the image will be used when browsing the media. It will not being displayed in the front end.
* Data Source: 
    * Choose one of the available data sources.
        * [CSV File](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---CSV-File)
        * [CSV URL](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---CSV-URL)
        * [JSON File](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---JSON-File)
        * [JSON URL](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---JSON-URL)
        * [CKAN URL](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---CKAN-URL)
    * Enter the URL or Upload a file for the selected data source.
    * Select one of the visualisation style.
    * Configure the Data settings. There is a help page link available for each of the data settings.


The Data Visualisation can be added to the page using the Component Media or embed the Media entity from the rich text editor.

***

## Technical description

### Module required for this media types

* CKAN Connect
* CKAN Data Visualisation
* Data Visualisation Framework
* CSV Data Visualisation
* JSON Data Visualisation

### Media Configuration

Media Source: Image

Fields: as listed above
