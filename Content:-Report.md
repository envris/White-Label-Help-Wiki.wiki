## Brief description

Content type **Report** for report pages.

***

## Detailed description

Content editors and site admins can add the basic page from "Content > Add content > Report" (/node/add/govcms_standard_page).

### Fields

The "Report" content type has the following fields:

* Title : Title of the page.
* ISBN (Document ID) :
* Copyright : Copyright information for the report.
* Updated date : Last updated date of the page.
* Temporal Range: 
* Published date : Published date of the page.
* CTA : The “Read More” link text when displayed in a list.
* Summary: Short summation of the report.
* Thumbnail : The thumbnail image when displayed in a list.
* Attachments: 
* Components:
* Legislation:
* Programs:
* Consultations:
* Associated With:
* Resource Type:
* Authors:
* Status : Status of the page.
* Superseded by : Superseded by other content.

### View modes

The "Report" content type has the following view modes configured:

* Full content
* Card Illustrative
* Card
* Flag Illustrative
* Flag
* Card Basic Illustrative
* Card Basic
* Teaser Illustrative
* Teaser
* Search Result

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
