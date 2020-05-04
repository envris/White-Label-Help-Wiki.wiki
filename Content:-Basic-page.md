## Brief description

Content type **Basic page** for generic pages, landing pages, home page, textual pages.

***

## Detailed description

Content editors and site admins can add the basic page from "Content > Add content > Basic page" (/node/add/govcms_standard_page).

### Fields

The "Basic page" content type has the following fields:

* Title : Title of the page.
* Components : A set of paragraphs/components for the main content of the page.
* Description : Short description about the page.
* Updated date : Last updated date of the page.
* Published date : Published date of the page.
* CTA : The “Read More” link text when displayed in a list.
* Thumbnail : The thumbnail image when displayed in a list.
* Status : Status of the page.
* Superseded by : Superseded by other content.

### View modes

The "Basic page" content type has the following view modes configured:

* Full content
* Card Illustrative
* Card
* Flag Illustrative
* Flag
* Card Basic Illustrative
* Card Basic
* Teaser Illustrative
* Teaser
* Embed
* Search Result

***

## Technical description

Package: Core

### Field Types

* Title : Default Drupal title field for content type.
* Components : field_components, Entity reference revisions | Paragraphs
* Description : field_description, Text (plain, long), required
* Updated date : field_updated_date, Date | Date & time
* Published date : field_published_date, Date | Date & time
* CTA : field_cta, Text (plain)
* Thumbnail : Entity Reference | Media: Image
* Status : field_status, Entity Reference | Taxonomy | Status, limit 1
* Superseded by : Entity Reference | Node: Article, Basic Page, Case Study, Event, Function, Project, Report, Report Content, Resource, Submission 

### View modes

* Full content
  * _To be updated_
* Card Illustrative
  * Image: Thumbnail | Rendered Entity | View mode: Card thumbnail
  * Meta: (blank)
  * Heading: Title | Default
  * Detail: Description | Plain text
  * CTA: CTA | Plain text
* Card
  * Meta: (blank)
  * Heading: Title | Default
  * Detail: Description | Plain text
  * CTA: CTA | Plain text
* Flag Illustrative
  * Image: Thumbnail | Rendered Entity | View mode: Flag thumbnail
  * Meta: (blank)
  * Heading: Title | Default
  * Detail: Description | Plain text
  * CTA: CTA | Plain text
* Flag
  * Meta: (blank)
  * Heading: Title | Default
  * Detail: Description | Plain text
  * CTA: CTA | Plain text
* Card Basic Illustrative
  * Image: Thumbnail | Rendered Entity | View mode: Card thumbnail
  * Heading: Title | Default
  * CTA: CTA | Plain text
* Card Basic
  * Heading: Title | Default
  * CTA: CTA | Plain text
* Teaser Illustrative
  * Image: Thumbnail | Rendered Entity | View mode: Teaser thumbnail
  * Heading: Title | Default | Link to content
  * Meta: (blank)
  * Detail: Description | Plain text
* Teaser
  * Heading: Title | Default | Link to content
  * Meta: (blank)
  * Detail: Description | Plain text
* Embed
  * Image: Thumbnail | Rendered Entity | View mode: Landscape
  * Meta: (blank)
  * Heading: Title | Default
  * Detail: Description | Plain text
* Search Result
  * Heading: Title | Default | Link to content
  * Meta: (blank)
  * Detail: Description | Plain text
