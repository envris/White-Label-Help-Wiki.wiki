## Brief description

Content type **Basic page** for generic pages, landing pages, home page, textual pages.

***

## Detailed description

Content editors and site admins can add the basic page from "Content > Add content > Basic page" (/node/add/govcms_standard_page).

### Fields

The "Basic page" content type has the following fields:

* [Title](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Title) : Title of the page.
* [Components](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Components) : A set of paragraphs/components for the main content of the page.
* [Description](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Description) : Short description about the page.
* [Updated date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Updated-date) : Last updated date of the page.
* [Published date](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Published-date) : Published date of the page.
* [CTA](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---CTA) : The “Read More” link text when displayed in a list.
* [Thumbnail](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Thumbnail) : The thumbnail image when displayed in a list.
* [Status](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Status) : Status of the page.
* [Superseded by](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Superseded-by) : Superseded by other content.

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

### Fields

As listed above.

**Specific field configuration for this content type**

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
