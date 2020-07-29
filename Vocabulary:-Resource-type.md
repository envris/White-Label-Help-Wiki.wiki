## Brief description

Taxonomy vocabulary "Resource type" for categories of resource (e.g. “Fact sheet”, “Publication”, "Guide"). Resource type is used as exposed metadata on some view modes. 

***

## Detailed description

To view the list of existing taxonomy terms for "Resource type" vocabulary, go to "Structure > Taxonomy > Resource type" (/admin/structure/taxonomy/manage/resource_type/overview).

Click "Add term" to add new resource type or click "Edit" to edit one of the existing resource type in the vocabulary.

The "Resource type" vocabulary has the following fields:
* Name : Name of the resource type. E.g. Fact Sheet, FAQ
* Description : Short description about the resource type
* Search Exclude (on by default) : This field will be used to exclude this taxonomy term from the search results.

### URL Pattern

The "Resource type" vocabulary has a [URL pattern](https://github.com/envris/White-Label-Help-Wiki/wiki/URL-Aliases) configured.

***

## Technical description

Package: Resources

Field types:
* Name : Default drupal taxonomy field
* Description : field_description, Text (plain, long)
* Search Exclude: field_search_exclude, boolean, default true

