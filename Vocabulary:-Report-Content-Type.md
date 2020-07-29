## Brief description

Taxonomy vocabulary "Report Content Type" is used for categories of report content (e.g. “Key finding”, “Recommendation”). Specific styles can be associated with types of report content (see the EPBC Act Review website for example). Report content type taxonomy pages are not intended for use as landing pages.

***

## Detailed description

To view the list of existing taxonomy terms for "Report Content Type" vocabulary, go to "Structure > Taxonomy > Report Content Type" (/admin/structure/taxonomy/manage/report_content_type/overview).

Click "Add term" to add new report content type or click "Edit" to edit one of the existing report content type in the vocabulary.

The "Report Content Type" vocabulary has the following fields:
* Name : Name of the report content type.
* Description : Short description about the report content type.
* Display As: The style used for the report content type.
* Search Exclude (on by default) : This field will be used to exclude this taxonomy term from the search results.

### URL Pattern

The "Report Content Type" vocabulary has a [URL pattern](https://github.com/envris/White-Label-Help-Wiki/wiki/URL-Aliases) configured.

***

## Technical description

Package: Resources

Field types:
* Name : Default drupal taxonomy field
* Description : field_description, Text (plain, long)
* Display As: field_display_as, List (text)
* Search Exclude: field_search_exclude, boolean, default true

