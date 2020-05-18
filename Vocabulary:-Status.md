## Brief description

Taxonomy vocabulary "Status" to set the state of the content, eg 'archived', 'current', 'proposed'.

***

## Detailed description

To view the list of existing taxonomy terms for "Status" vocabulary, go to "Structure > Taxonomy > Status" (/admin/structure/taxonomy/manage/status/overview).

Click "Add term" to add new location or click "Edit" to edit one of the existing location in the vocabulary.

The "Status" vocabulary has the following fields:
* Name : Name of the status. E.g. "Archived"
* Description : Short description about the status
* Search Exclude (on by default) : This field will be used to exclude this taxonomy term from the search results.

### URL Pattern

The "Status" vocabulary has a [URL pattern](https://github.com/envris/White-Label-Help-Wiki/wiki/URL-Aliases) configured.

***

## Technical description

Package: Core

Field types:
* Name : Default drupal taxonomy field
* Description : field_description, Text (plain, long)
* Search Exclude: field_search_exclude, boolean, default true

