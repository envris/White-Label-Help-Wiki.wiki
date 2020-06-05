## Brief description

Use this field to override a pages default hero banner content. 

***

## Detailed description

The following fields are provided to override various aspects of a pages hero banner:

* [Title Override](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component-Title-Override): Used to override the main title of the hero banner (Default is the page title)
* [Blurb](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component-Blurb): Used to add additional information to the hero banner
* [Image](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component-Image): A media field to reference an uploaded image.
* [CTA](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component-CTA): Provides a Call to action link within the banner.
* [Colour Scheme](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component-Colour-Scheme): Alters the colour scheme of the hero banner
  * Options are Light or Dark

***

## Technical description

The hero Banner override paragraph is never directly rendered anywhere on the site. It is used as a configuration which is loaded from the entity on each page. The values are then applied to the `white_label_hero_banner` theme which overrides the **Page title** block
