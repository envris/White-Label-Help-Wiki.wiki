## Brief description

The Card Illustrative view mode.

***

## Detailed description

### Regions

The Card Illustrative view mode has the following regions:

* **Image**
* **Meta**
* **Heading**
* **Detail**
* **CTA**

### Nodes

The Card Illustrative view mode is configured on the following nodes:

#### [Basic Page][basic-page-link], [Case Study][case-study-link], [Function][function-link], [Project][project-link], [Report Content][report-content-link]
* **Image**: [Thumbnail][thumbnail-link]
* **Meta**: (Blank)
* **Heading**: [Title][title-link]
* **Detail**: [Description][description-link]
* **CTA**: [CTA][cta-link]

#### [Article][article-link]
* **Image**: [Thumbnail][thumbnail-link]
* **Meta**: [Published Date][published-date-link], [Article Type][article-type-link]
* **Heading**: [Title][title-link]
* **Detail**: [Description][description-link]
* **CTA**: [CTA][cta-link]

#### [Event][event-link]
* **Image**: [Thumbnail][thumbnail-link]
* **Meta**: [Event Start Date][start-date-link], [Location][location-link]
* **Heading**: [Title][title-link]
* **Detail**: [Description][description-link]
* **CTA**: [CTA][cta-link]

#### [Report][report-link], [Resource][resource-link]
* **Image**: [Thumbnail][thumbnail-link]
* **Meta**: [Resource Type][resource-type-link]
* **Heading**: [Title][title-link]
* **Detail**: [Description][description-link]
* **CTA**: [CTA][cta-link]

### Components

The Card Illustrative view mode is configured on the following components:

#### [Item][component-item-link]
* **Image**: [Image][component-item-image-link]
* **Meta**: (Blank)
* **Heading**: [Heading][component-heading-link]
* **Detail**: [Description][component-item-summary-link]
* **CTA**: [CTA][component-item-url-link]

***

## Technical description

### Nodes

The node's field properties are as follow:

#### [Thumbnail][thumbnail-link]
* Formatter: Render Entity
* View mode: Card

#### [Title][title-link]
* Formatter: Default
* Link: No
* Wrapper: h2

#### [Description][description-link]
* Formatter: Plain text

#### [CTA][cta-link]
* Formatter: Plain text

#### [Published Date][published-date-link]
* Formatter: Default
* Date format: White Label Short Date

#### [Article Type][article-type-link]
* Formatter: Label
* Link: No

#### [Event Start Date][start-date-link]
* Formatter: Default
* Date format: White Label Short Date

#### [Location][location-link]
* Formatter: Plain text

#### [Resource Type][resource-type-link]
* Formatter: Label
* Link: No

### Components

The component's field properties are as follow:

#### [Image][component-item-image-link]
* Formatter: Render Entity
* View mode: Default

#### [Heading][component-heading-link]
* Formatter: Plain text

#### [Description][component-item-summary-link]
* Formatter: Default

#### [CTA][component-item-url-link]
* Formatter: Link


<!-- Node link references -->
[article-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Content:-Article
[basic-page-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Content:-Basic-page
[case-study-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Content:-Case-Study
[event-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Content:-Event
[function-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Content:-Function
[project-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Content:-Project
[report-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Content:-Report
[report-content-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Content:-Report-Content
[resource-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Content:-Resource
[submission-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Content:-Submission
<!-- Node field link references -->
[thumbnail-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Thumbnail
[published-date-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Published-date
[start-date-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Start-date
[article-type-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Article-Type
[resource-type-link]:https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Resource-Type 
[location-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Location
[title-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Title
[description-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---Description
[cta-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Node---CTA
<!-- Component link references -->
[component-item-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Component:-Item
<!-- Component field link references -->
[component-item-image-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component---Item-Image
[component-heading-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component---Heading
[component-item-summary-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component---Item-Summary
[component-item-url-link]: https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Component---Item-Url
