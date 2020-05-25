## Brief description

User roles and permissions for the White Label Site.

***

## Detailed description

The WLS is configured with the following user roles and permissions:
* **Anonymous user**
  * Only can view published content
* **Content Author**
  * View published and unpublished content
  * Can create and delete all content types except basic page
  * Can edit all content types
  * Can create, edit and delete all media except for Embedded iframe
  * Can perform [content moderation](https://github.com/envris/White-Label-Help-Wiki/wiki/Content-Moderation): "Archive", "Create New Draft" and "Needs Review"
  * Can edit taxonomy vocabularies: Theme, Audience, Program, Consultation, Party
  * Can configure report and report content as book, child pages and manage the hierarchy
  * Can create and edit URL alias for content
* **Content Approver**
  * Can do all that Content Author can do
  * Can perform all [content moderation](https://github.com/envris/White-Label-Help-Wiki/wiki/Content-Moderation) actions which include publishing content.
* **Site Editor**
  * Can do all that Content Author and Content approver can do
  * Can create and delete Basic page content type
  * Can edit webform and view responses
* **Site Administrator**
  * Have all permissions
  * Other that what has been mentioned above, Site administrator can also do the following
    * Create embedded iframes media
    * Create and delete webforms
    * Create, edit and delete views
    * Create, edit and delete custom content blocks
    * Administer URL redirections
    * Use the "Unrestricted text" text format (when using the rich text editor)

Anonymous user is all public users who view the website. The other four roles are admin roles who can login to the CMS to manage the website content and configuration. When users being created in the CMS, they can be assign to one or many roles.

***

## Technical description

User roles and permissions already listed above.
