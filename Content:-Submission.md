## Brief description

Content type **Submission** which will be submitted by persons who are not the main web content authors. It is part of the Consultation package. 

***

## Detailed description

Content editors and site admins can add the submission from "Content > Add content > Submission" (/node/add/submission).

The "Submission" content type has the following fields:
* Title : Title of the submission.
* Components : A set of paragraphs for the main content of the submission page.
* CTA : The “Read More” link text when displayed in a list.
* Description : Short description about the submission.
* Updated date : Last updated date of the submission.
* Published date : Published date of the submission.
* Attachments : Document attachments for the submission.
* Submitted by : Submitter name.
* Consultation : Consultation related to the submission.
* Themes : Theme to categorise the submission.
* Tags : Tag to categorise the submission.
* Regions: Region to categorise the submission.
* Stakeholder types : Stakeholder type (audience) to categorise the submission.
* Programs :  Program to categorise the submission.
* Meta Tags: Meta tags information for this submission page.

***

## Technical description

Package: Consultation

Field Types:
* Title : Default Drupal title field for content type.
* Components : field_components, Entity reference revisions | Paragraphs
* CTA : field_cta, Text (plain)
* Description : field_description, Text (plain, long), required
* Updated date : field_updated_date, Date | Date & time
* Published date : field_published_date, Date | Date & time
* Attachments : field_attachments, Entity Reference | Media | Document, unlimited
* Submitted by : field_submitted_by, Text (plain), required
* Consultation : field_consultation, Entity Reference | Taxonomy | Consultation, limit 1
* Themes : field_theme, Entity Reference | Taxonomy | Theme, unlimited
* Tags : field_tag, Entity Reference | Taxonomy | Tag, unlimited
* Regions: field_region, Entity Reference | Taxonomy | Region, unlimited
* Stakeholder types : field_stakeholder_type, Entity Reference | Audience | Theme, unlimited
* Programs :  field_program, Entity Reference | Taxonomy | Program, unlimited
* Meta Tags: field_meta_tags, Meta tags

