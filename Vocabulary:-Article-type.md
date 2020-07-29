## Brief description

Taxonomy vocabulary "Article Type" to indicate the type of article. E.g. media release, article, news, etc. The article type appears as exposed metadata on some article view modes.

***

## Detailed description

To view the list of existing taxonomy terms for "Article Type" vocabulary, go to "Structure > Taxonomy > Article Type" (/admin/structure/taxonomy/manage/article_type/overview).

Click "Add term" to add new article type or click "Edit" to edit one of the existing article type in the vocabulary.

The "Article Type" vocabulary has the following fields:
* Name : Name of the article type. E.g. Media Release, News
* Description : Short description about the article type
* Search Exclude (on by default) : Exclude this article type from the search results.

### URL Pattern

The "Article type" vocabulary has a [URL pattern](https://github.com/envris/White-Label-Help-Wiki/wiki/URL-Aliases) configured.

***

## Technical description

Package: Core

Field types:
* Name : Default drupal taxonomy field
* Description : field_description, Text (plain, long)
* Search Exclude: field_search_exclude, boolean, default true

