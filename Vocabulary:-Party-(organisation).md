## Brief description

Taxonomy vocabulary "Party (organisation)" to store the list of organisations and individuals. This taxonomy can be used to set the owner of a content.

***

## Detailed description

To view the list of existing taxonomy terms for "Party" vocabulary, go to "Structure > Taxonomy > Party (organisation)" (/admin/structure/taxonomy/manage/party/overview).

Click "Add term" to add new organisation/individual or click "Edit" to edit one of the existing term in the vocabulary.

The "Party" vocabulary has the following fields:
* Name : Name of the organisation or individual.
* Description : Short description about the organisation or individual.
* [Components](https://github.com/envris/White-Label-Help-Wiki/wiki/Field:-Taxonomy---Components): A set of various components for the main content of the page.
* URL: Internal or external URL that link to the legislation.
* Image: Image can be used to upload the logo of the organisation.
* CTA: The “Read More” link text when displayed in a list.
* Search Exclude : Exclude this organisation or individual from the search results.
* Sticky at top of lists: Promote this organisation or individual to top of lists.
* Meta tags: Add meta tags information for this organisation or individual page.

"Relations" field can be used to set an individual as the child terms of the organisation.

### URL Pattern

The "Party" vocabulary has a [URL pattern](https://github.com/envris/White-Label-Help-Wiki/wiki/URL-Aliases) configured.

***

## Technical description

Package: Personas

Field types:
* Name : Default Drupal taxonomy field
* Description : field_description, Text (plain, long)
* Components
* URL: field_url, Link
* Image: field_image, Entity Reference | Media Image
* CTA: field_cta, Text (plain)
* Search Exclude: field_search_exclude, boolean, default false
* Sticky at top of lists: field_sticky, boolean, default false
* Meta tags: field_meta_tags, Meta tags

