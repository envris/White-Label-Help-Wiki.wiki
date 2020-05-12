## Brief description

Taxonomy vocabulary "Program" to store list of programs for a site that support multiple programs.

***

## Detailed description

To view the list of existing taxonomy terms for "Program" vocabulary, go to "Structure > Taxonomy > Program" (/admin/structure/taxonomy/manage/program/overview).

Click "Add term" to add new program or click "Edit" to edit one of the existing program in the vocabulary.

The "Program" vocabulary has the following fields:
* Name : Name of the program.
* Description : Short description about the program.
* Image: Image for the program page.
* Components: A set of paragraphs for the main content of the program page.
* Summary: Summary content for the program page.
* Thumbnail: Thumbnail image when displayed in a list.
* CTA: The “Read More” link text when displayed in a list.
* Search Exclude : Exclude this program from the search results.

### URL Pattern

The "Program" vocabulary has a [URL pattern](https://github.com/envris/White-Label-Help-Wiki/wiki/URL-Aliases) configured.

***

## Technical description

Package: Program

Field types:
* Name : Default Drupal taxonomy field
* Description : field_description, Text (plain, long)
* Image: field_image, Entity Reference | Media Image
* Components: Entity reference revisions | Paragraphs
* Summary: field_summary, Text (formatted, long)
* Thumbnail: field_thumbnail, Entity Reference | Media Image
* CTA: field_cta, Text (plain)
* Search Exclude: field_search_exclude, boolean, default false

