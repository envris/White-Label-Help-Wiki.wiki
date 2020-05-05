## Brief description

Content type **Report** for report pages.

***

## Detailed description

Content editors and site admins can add the basic page from "Content > Add content > Report" (/node/add/report).

### Fields

The "Report" content type has the following fields:

* [Title](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Title)
: Title of the page.
* [Description](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Description)
: Short description about the page.
* [Thumbnail](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Thumbnail)
: The thumbnail image when displayed in a list.
* [CTA](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---CTA)
: The “Read More” link text when displayed in a list.
* [Published date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Published-date)
: Published date of the page.
* [Updated date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Updated-date)
: Last updated date of the page.
* [Start date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Start-Date)
: The start date of an event.
* [End date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---End-Date)
: The end date of an event.
* [Status](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Status)
: Status of the page.
* [Summary](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Summary)
: Summary content of the page.
* [Attachments](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Attachments)
: Media related to the page.
* [Copyright](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Copyright)
: Copyright information.
* [ISBN (Document ID)](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---ISBN)
: The document ID.
* [Components](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Components)
: A set of paragraphs/components for the main content of the page.
* [Sidebar Components](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Sidebar-Components)
: A set of paragraphs/components on the sidebar of the page.
* [Meta Tags](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Meta-Tags)
: Meta tags information for the page.
* [Search Exclude](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Search-Exclude)
: Exclude the page from search results.
* [Superseded by](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Superseded-by)
: Superseded by other content.
* [Legislation](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Legislations)
: Legislation to categorise the page.
* [Programs](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Programs)
: Program to categorise the page.
* [Consultations](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Consultations)
: Consultation related to the page.
* [Associated With](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Associated-With)
: The content related to this page.
* [Resource type](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Resource-Type)
: The type of resource to categorise the page.
* [Authors (Party)](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Authors)
: Authors of the page.

### View modes

The "Report" content type has the following view modes configured:

* Full Content
* [Card Illustrative](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Card-Illustrative)
* [Card](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Card)
* [Flag Illustrative](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Flag-Illustrative)
* [Flag](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Flag)
* [Card Basic Illustrative](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Card-Basic-Illustrative)
* [Card Basic](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Card-Basic)
* [Teaser Illustrative](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Teaser-Illustrative)
* [Teaser](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Teaser)
* [Search Result](https://github.com/envris/White-Label-Help-Wiki/wiki/View-Modes:-Node---Search-Result)

***

## Technical description

Package: Core

### Field Types

As listed above.

### View modes

* Full content
  * _To be updated_
* Card Illustrative
  * Image: Thumbnail | Rendered Entity | View mode: Card thumbnail
  * Meta: Resource Type | Label | No link
  * Heading: Title | Default
  * Detail: Description | Plain text
  * CTA: CTA | Plain text | link to content
* Card
  * Meta: Resource Type | Label | No link
  * Heading: Title | Default
  * Detail: Description | Plain text
  * CTA: CTA | Plain text
* Flag Illustrative
  * Image: Thumbnail | Rendered Entity | View mode: Flag thumbnail
  * Meta: Resource Type | Label | No link
  * Heading: Title | Default
  * Detail: Description | Plain text
  * CTA: CTA | Plain text | link to content
* Flag
  * Meta: Resource Type | Label | No link
  * Heading: Title | Default
  * Detail: Description | Plain text
  * CTA: CTA | Plain text | link to content
* Card Basic Illustrative
  * Image: Thumbnail | Rendered Entity | View mode: Card thumbnail
  * Heading: Title | Default
  * CTA: CTA | Plain text | link to content
* Card Basic
  * Heading: Title | Default
  * CTA: CTA | Plain text | link to content
* Teaser Illustrative
  * Image: Thumbnail | Rendered Entity | View mode: Teaser thumbnail
  * Heading: Title | Default | Link to content
  * Meta: Resource Type | Label | No link
  * Detail: Description | Plain text
* Teaser
  * Heading: Title | Default | Link to content
  * Meta: Resource Type | Label | No link
  * Detail: Description | Plain text
* Search Result
  * Heading: Title | Default | Link to content
  * Meta: Resource Type | Label | No link
  * Detail: Description | Plain text
