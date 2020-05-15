# Content Moderation

## Brief description

All content types use the Editorial workflow to control which roles can transition content to different states.

***

## Detailed description

The set of states for the Editorial workflow are:
* Draft
* Needs Review
* Published
* Archived

***

## Technical description

Content can transition to Published from any of the previous states. User roles determine who can use each of the transitions. The roles available are:

* Content Author - Can create new content and send it for review.
* Content Approver - Can review content and send back to draft, publish or archive it. 
* Site Editor - Can use all transitions
* Administrator - Can use all transitions
