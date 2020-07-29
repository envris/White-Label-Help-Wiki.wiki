## Brief description

The "Embedded Map" media type is for embedding maps to the site from map services such as NationalMap. Any map service that provides an embed link can be used.

***

## Detailed description

The "Embedded Map" media type consists of maps that are available to be embedded onto the content page throughout the White Label site.

To add new "Embedded Map" media:
* Go to Content → Media → Add Media → Embedded map

The embedded map has these fields:
* [Name](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Name): Enter the media name.
* [Image](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Image): Upload an image (recommended: a screenshot of the map). This image will be used as a thumbnail when browsing the media. It will not be displayed in the front end.
* [URL](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---URL): The URL of the map to be embedded. The map service should provide a "share" URL which should be used here.
* [Aspect ratio](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Aspect-ratio): Set the aspect ratio of the map (width:height - recommended ratio is 4:3)
* [Caption](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Caption)(optional)
* [Accessible description](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Accessible-Description-or-Transcript) (optional)

The map can be added to the content using the Component Media or embed the Media entity from the rich text editor.

***

## Technical description

The "Embedded Map" media type has the following fields:

* [Title](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Title)
* [URL](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---URL)
* [Image](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Image)
* [Aspect ratio](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Aspect-ratio)
* [Caption](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Caption)
* [Accessible description](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Media---Accessible-Description-or-Transcript) 

Further customisation of the "Embedded Map" media type can be done via "/admin/structure/media/manage/embedded_map".
