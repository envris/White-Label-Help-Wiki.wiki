## Brief description

Content type **Project** for activities and projects that form part of Programs of work.

***

## Detailed description

Content editors and site admins can add the project from "Content > Add content > Project" (/node/add/project).

The "Project" content type has the following fields:
* Title : Title of the project.
* Components : A set of paragraphs for the main content of the project page.
* Summary: Summary content of the project.
* Description : Short description about the project.
* Updated date : Last updated date of the project.
* Published date : Published date of the project.
* Superseded by : Superseded by other project.
* CTA : The “Read More” link text when displayed in a list.
* Thumbnail : The thumbnail image when displayed in a list.
* Search Exclude : Exclude this project from search results.
* Status : Status of the project.
* Themes : Theme to categorise the project.
* Tags : Tag to categorise the project.
* Regions : Region to categorise the project.
* Audiences : Audience to categorise the project.
* Legislation : Legislation to categorise the project.
* Relevant Parties : Party to categorise the project.
* Programs :  Program to categorise the project.
* Associated with : Functions associated with the project.
* Meta Tags : Meta tags information for this project page.
* [Temporal Range](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Temporal-range): Time period that this content relates to
    * Start Date
    * End Date

### View modes

The "Project" content type has the following view modes configured:

#### Full Content - White Label Sidebar Right

The Full Content - White Label Sidebar Right is configured as follow:

* Main Content
  * Components
* Sidebar Right
  * Sidebar Components
  * Published
  * Last updated
  * Status
  * Superseded by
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
* [Search Result](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Search-Result)

### URL Pattern

The "Project" content type has a [URL pattern](https://github.com/envris/White-Label-Help-Wiki/wiki/URL-Aliases) configured.

***

## Technical description

Package: Project

Field Types:
* Title : Default Drupal title field for content type.
* Components : field_components, Entity reference revisions | Paragraphs
* Summary : field_summary, Text (formatted, long)
* Description : field_description, Text (plain, long), required
* Updated date : field_updated_date, Date | Date & time
* Published date : field_published_date, Date | Date & time
* Superseded by : Entity Reference | Node: Project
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
* Associated with : field_associated_with, Entity Reference | Node | Function
* Meta Tags : field_meta_tags, Meta tags
* Temporal Range: Field Group | Detail
    * Start Date: field_start_date, Date | Date & time
    * End Date: field_end_date, Date | Date & time

