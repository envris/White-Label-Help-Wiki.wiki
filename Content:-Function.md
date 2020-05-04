## Brief description

Content type **Function** for department regulatory functions.

***

## Detailed description

Content editors and site admins can add the function from "Content > Add content > Function" (/node/add/function).

The "Function" content type has the following fields:

* [Title](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Title) : Title of the page.
* [Description](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Description) : Short description about the page.
* [Thumbnail](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Thumbnail) : The thumbnail image when displayed in a list.
* [CTA](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---CTA) : The “Read More” link text when displayed in a list.
* [Components](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Components) : A set of paragraphs/components for the main content of the page.
* [Published date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Published-date) : Published date of the page.
* [Updated date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Updated-date) : Last updated date of the page.
* Summary: Summary content of this function.
* Superseded by : Superseded by other function.
* Search Exclude : Exclude this function from search results.
* Status : Status of the function.
* Themes : Theme to categorise the function.
* Tags : Tag to categorise the function.
* Regions : Region to categorise the function.
* Audiences : Audience to categorise the function.
* Legislation : Legislation to categorise the function.
* Parties : Party to categorise the function.
* Programs :  Program to categorise the function.
* Consultations : Consultations related to the function.
* Meta Tags : Meta tags information for this function page.

***

## Technical description

Package: Function

Field Types:
* Title : Default Drupal title field for content type.
* Components : field_components, Entity reference revisions | Paragraphs
* Summary : field_summary, Text (formatted, long)
* Description : field_description, Text (plain, long), required
* Updated date : field_updated_date, Date | Date & time
* Published date : field_published_date, Date | Date & time
* Superseded by : Entity Reference | Node: Function
* CTA : field_cta, Text (plain)
* Thumbnail : Entity Reference | Media: Image
* Search Exclude : field_search_exclude, Boolean, default: false
* Status : field_status, Entity Reference | Taxonomy | Status, limit 1
* Themes : field_themes, Entity Reference | Taxonomy | Theme, unlimited
* Tags : field_tags, Entity Reference | Taxonomy | Tag, unlimited
* Regions : field_regions, Entity Reference | Taxonomy | Region, unlimited
* Audiences : field_audiences, Entity Reference | Taxonomy | Audience, unlimited
* Legislation :  field_legislations, Entity Reference | Taxonomy | Legislation, unlimited
* Parties :  field_parties, Entity Reference | Taxonomy | Party, unlimited
* Programs :  field_programs, Entity Reference | Taxonomy | Program, unlimited
* Consultations : field_consultations, Entity Reference | Taxonomy | Consultation, unlimited
* Meta Tags : field_meta_tags, Meta tags

