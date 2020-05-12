## Brief description

Content type **Submission** which will be submitted by persons who are not the main web content authors. It is part of the Consultation package. 

***

## Detailed description

Content editors and site admins can add the submission from "Content > Add content > Submission" (/node/add/submission).

The "Submission" content type has the following fields:
The "Article" content type has the following fields:

* [Title](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Title) : Title of the page.
* [Description](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Description) : Short description about the page.
* [CTA](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---CTA) : The “Read More” link text when displayed in a list.
* [Components](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Components) : A set of paragraphs/components for the main content of the page.
* [Published date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Published-date) : Published date of the page.
* [Updated date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Updated-date) : Last updated date of the page.
* Attachments : Document attachments for the submission.
* Submitted by : Submitter name.
* Consultation : Consultation related to the submission.
* Themes : Theme to categorise the submission.
* Tags : Tag to categorise the submission.
* Regions: Region to categorise the submission.
* Stakeholder types : Stakeholder type (audience) to categorise the submission.
* Programs :  Program to categorise the submission.
* Meta Tags: Meta tags information for this submission page.

### View modes

The "Submission" content type has the following view modes configured:

#### Full Content - White Label Sidebar Right

The Full Content - White Label Sidebar Right is configured as follow:

* Main Content
  * Components
* Sidebar Right
  * Download
  * In response to
  * Submitted by
  * Themes
  * Regions
  * Audience
  * Tagged with

#### Others

* [Card](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Card)
* [Flag](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Flag)
* [Card Basic](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Card-Basic)
* [Teaser](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Teaser)
* [Search Result](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Search-Result)

### URL Pattern

The "Consultation" content type has a [URL pattern](https://github.com/envris/White-Label-Help-Wiki/wiki/URL-Aliases) configured.

***

## Technical description

Package: Consultation

Field Types:
* Title : Default Drupal title field for content type.
* Components : field_components, Entity reference revisions | Paragraphs
* CTA : field_cta, Text (plain)
* Description : field_description, Text (plain, long), required
* Updated date : field_updated_date, Date | Date & time
* Published date : field_published_date, Date | Date & time
* Attachments : field_attachments, Entity Reference | Media | Document, unlimited
* Submitted by : field_submitted_by, Text (plain), required
* Consultation : field_consultation, Entity Reference | Taxonomy | Consultation, limit 1
* Themes : field_theme, Entity Reference | Taxonomy | Theme, unlimited
* Tags : field_tag, Entity Reference | Taxonomy | Tag, unlimited
* Regions: field_region, Entity Reference | Taxonomy | Region, unlimited
* Stakeholder types : field_stakeholder_type, Entity Reference | Audience | Theme, unlimited
* Programs :  field_program, Entity Reference | Taxonomy | Program, unlimited
* Meta Tags: field_meta_tags, Meta tags

