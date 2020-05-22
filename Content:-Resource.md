## Brief description

Content type **Resource** or publication is information or attachments relating to other content on the site. It can be embedded in components.

***

## Detailed description

Content editors and site admins can add the resource from "Content > Add content > Resource" (/node/add/resource).

The "Resource" content type has the following fields:
* Title : Title of the resource.
* Components : A set of paragraphs for the main content of the resource page.
* CTA : The “Read More” link text when displayed in a list.
* Description : Short description about the resource.
* [Temporal Range](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Temporal-range): Time period that this content relates to
    * Start Date
    * End Date
* Updated date : Last updated date of the resource.
* Published date : Published date of the resource.
* Status : Status of the resource.
* Superseded by : Superseded by other resource.
* Attachments : Document attachments for the resource.
* Summary: Summary content of the resource.
* External resource link: Link to external resource.
* Thumbnail : The thumbnail image when displayed in a list.
* Themes : Theme to categorise the resource.
* Tags : Tag to categorise the resource.
* Regions : Region to categorise the resource.
* Audiences : Audience to categorise the resource.
* Legislation : Legislation to categorise the resource.
* Relevant Parties : Party to categorise the resource.
* Programs :  Program to categorise the resource.
* Consultations : Consultations related to the resource.
* Associated with : Other content associated with the resource.
* Resource type: Type of resource (E.g. Fact sheet, FAQ)
* [Authors (Party)](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Authors)
: Authors of the page.
* [Meta Tags](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Meta-Tags)
: Meta tags information for the page.
* [Search Exclude](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Search-Exclude)
: Exclude the page from search results.

### View modes

The "Resource" content type has the following view modes configured:

#### Full Content - White Label Sidebar Right

The Full Content - White Label Sidebar Right is configured as follow:

* Main Content
  * Components
* Sidebar Right
  * Download
  * Sidebar Components
  * Resource type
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

The "Resource" content type has a [URL pattern](https://github.com/envris/White-Label-Help-Wiki/wiki/URL-Aliases) configured.

***

## Technical description

Package: Resource

Field Types:
* Title : Default Drupal title field for content type.
* Components : field_components, Entity reference revisions | Paragraphs
* CTA : field_cta, Text (plain)
* Description : field_description, Text (plain, long), required
* Temporal Range: Date Range | Date only
* Updated date : field_updated_date, Date | Date & time
* Published date : field_published_date, Date | Date & time
* Status : field_status, Entity Reference | Taxonomy | Status, limit 1
* Superseded by : Entity Reference | Node: Resource
* Attachments : field_attachments, Entity Reference | Media | Document, unlimited
* Summary : field_summary, Text (formatted, long)
* External resource link: field_external_resource_link, Link
* Thumbnail : Entity Reference | Media: Image
* Themes : field_themes, Entity Reference | Taxonomy | Theme, unlimited
* Tags : field_tags, Entity Reference | Taxonomy | Tag, unlimited
* Regions : field_regions, Entity Reference | Taxonomy | Region, unlimited
* Audiences : field_audiences, Entity Reference | Taxonomy | Audience, unlimited
* Legislation :  field_legislations, Entity Reference | Taxonomy | Legislation, unlimited
* Relevant Parties :  field_parties, Entity Reference | Taxonomy | Party, unlimited
* Programs :  field_programs, Entity Reference | Taxonomy | Program, unlimited
* Consultations : field_consultations, Entity Reference | Taxonomy | Consultation, unlimited
* Associated with : field_associated_with, Entity Reference | Node | [Project, Function, Report, Report Content, Resource, Case Study]
* Status : field_resource_type, Entity Reference | Taxonomy | Resource type, limit 1


