## Brief description

Content type **Function** for department regulatory functions.

***

## Detailed description

Content editors and site admins can add the function from "Content > Add content > Function" (/node/add/function).

The "Function" content type has the following fields:
* Title : Title of the function.
* Components : A set of paragraphs for the main content of the function page.
* Summary: Summary content of this function.
* Description : Short description about the function.
* Updated date : Last updated date of the function.
* Published date : Published date of the function.
* Superseded by : Superseded by other function.
* CTA : The “Read More” link text when displayed in a list.
* Thumbnail : The thumbnail image when displayed in a list.
* Search Exclude : Exclude this function from search results.
* Status : Status of the function.
* Themes : Theme to categorise the function.
* Tags : Tag to categorise the function.
* Regions : Region to categorise the function.
* Audiences : Audience to categorise the function.
* Legislations : Legislation to categorise the function.
* Parties : Party to categorise the function.
* Programs :  Program to categorise the function.
* Consultations : Consultations related to the function.
* Meta tags : Meta tags information for this function page.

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
* Status : field_status, Entity Reference | Taxonomy | Consultation, limit 1
* Themes : field_themes, Entity Reference | Taxonomy | Theme, unlimited
* Tags : field_tags, Entity Reference | Taxonomy | Tag, unlimited
* Regions : field_regions, Entity Reference | Taxonomy | Region, unlimited
* Audiences : field_audiences, Entity Reference | Audience | Theme, unlimited
* Legislations :  field_legislations, Entity Reference | Taxonomy | Legislation, unlimited
* Parties :  field_parties, Entity Reference | Taxonomy | Party, unlimited
* Programs :  field_programs, Entity Reference | Taxonomy | Program, unlimited
* Consultations : field_consultations, Entity Reference | Taxonomy | Consultation, unlimited
* Meta tags : field_meta_tags, Meta tags

