## Brief description

Taxonomy vocabulary "Audience" to store the list of content target audience for the White Label Site.

***

## Detailed description

To view the list of existing taxonomy terms for "Audience" vocabulary, go to "Structure > Taxonomy > Audience" (/admin/structure/taxonomy/manage/audience/overview).

Click "Add term" to add new audience or click "Edit" to edit one of the existing audience in the vocabulary.

The "Audience" vocabulary has the following fields:
* Name : Name of the audience.
* Description : Short description about the audience.
* Body: Body content for the audience page.
* Icon: Icon for the audience page.
* Image: Image for the audience page.
* Thumbnail: Thumbnail image when displayed in a list.
* CTA: The “Read More” link text when displayed in a list.
* Search Exclude : Exclude this audience from the search results.
* Sticky at top of lists: Promote this audience to top of lists.
* Meta tags: Add meta tags information for this audience page.
### URL Pattern

The "Audience" vocabulary has a [URL pattern](https://github.com/envris/White-Label-Help-Wiki/wiki/URL-Aliases) configured.

***

## Technical description

Package: Personas

Field types:
* Name : Default Drupal taxonomy field
* Description : field_description, Text (plain, long)
* Body: field_body, Text (formatted, long)
* Icon: field_icon, List (text)
* Image: field_image, Entity Reference | Media Image
* Thumbnail: field_thumbnail, Entity Reference | Media Image
* CTA: field_cta, Text (plain)
* Search Exclude: field_search_exclude, boolean, default false
* Sticky at top of lists: field_sticky, boolean, default false
* Meta tags: field_meta_tags, Meta tags

