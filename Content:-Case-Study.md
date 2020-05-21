## Brief description

Content type **Case Study**. A case study of a topic, typically embedded into another page via "components".

***

## Detailed description

Content editors and site admins can add the case study from "Content > Add content > Case Study" (/node/add/case_study).

The "Case Study" content type has the following fields:
* [Title](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Title) : Title of the page.
* [Description](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Description) : Short description about the page.
* [Thumbnail](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Thumbnail) : The thumbnail image when displayed in a list.
* [CTA](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---CTA) : The “Read More” link text when displayed in a list.
* [Components](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Components) : A set of paragraphs/components for the main content of the page.
* [Published date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Published-date) : Published date of the page.
* [Updated date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Updated-date) : Last updated date of the page.
* Summary: Summary content of the case study.
* Search Exclude : Exclude this case study from search results.
* Status : Status of the case study.
* Themes : Theme to categorise the case study.
* Tags : Tag to categorise the case study.
* Regions : Region to categorise the case study.
* Audiences : Audience to categorise the case study.
* Legislation : Legislation to categorise the case study.
* Relevant Parties : Party to categorise the case study.
* Programs :  Program to categorise the case study.
* Associated with : Project, Function, Report, Report Content or Resource associated with the case study.
* [Temporal Range](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Temporal-range):
    * Start Date
    * End Date

### View modes

The "Case Study" content type has the following view modes configured:

#### Full Content - White Label Sidebar Right

The Full Content - White Label Sidebar Right is configured as follow:

* Main Content
  * Components
* Sidebar Right
  * Sidebar Components
  * Published
  * Last updated
  * Status
  * Involved parties
  * Themes
  * Relevant programs
  * Time period
  * Regions
  * Relevant legislation
  * Audience
  * Tagged with
  * Associated with

#### Others

* [Card Illustrative](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Card-Illustrative)
* [Card](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Card)
* [Flag Illustrative](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Flag-Illustrative)
* [Flag](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Flag)
* [Card Basic Illustrative](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Card-Basic-Illustrative)
* [Card Basic](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Card-Basic)
* [Teaser Illustrative](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Teaser-Illustrative)
* [Teaser](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Teaser)
* [Embed](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Embed)
* [Search Result](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Search-Result)


### URL Pattern

The "Case Study" content type has a [URL pattern](https://github.com/envris/White-Label-Help-Wiki/wiki/URL-Aliases) configured.

***
## Technical description

Package: Case Study

Field Types:
* Title : Default Drupal title field for content type.
* Components : field_components, Entity reference revisions | Paragraphs
* Summary : field_summary, Text (formatted, long)
* Description : field_description, Text (plain, long), required
* Updated date : field_updated_date, Date | Date & time
* Published date : field_published_date, Date | Date & time
* CTA : field_cta, Text (plain)
* Thumbnail : Entity Reference | Media: Image
* Search Exclude : field_search_exclude, Boolean, default: false
* Status : field_status, Entity Reference | Taxonomy | Status, limit 1
* Themes : field_themes, Entity Reference | Taxonomy | Theme, unlimited
* Tags : field_tags, Entity Reference | Taxonomy | Tag, unlimited
* Regions : field_regions, Entity Reference | Taxonomy | Region, unlimited
* Audiences : field_audiences, Entity Reference | Taxonomy | Audience, unlimited
* Legislation :  field_legislations, Entity Reference | Taxonomy | Legislation, unlimited
* Relevant Parties :  field_parties, Entity Reference | Taxonomy | Party, unlimited
* Programs :  field_programs, Entity Reference | Taxonomy | Program, unlimited
* Associated with : field_associated_with, Entity Reference | Node | Project, Function, Report, Report Content, Resource
* Temporal Range: Field Group | Detail
    * Start Date: field_start_date, Date | Date & time
    * End Date: field_end_date, Date | Date & time
