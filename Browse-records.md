The Records browse view shows you every record for all of the items in the dataset. 

The records display in a table similar to that in the individual item view. Most of the columns are determined by the form for this dataset. You can navigate horizontally in the table using the right and left arrows in the header of the table.

Every row in the record table will include, in addition to columns for the form data:
* A checkbox;
* the Record number followed by an edit button (pencil) and expand button (ellipses);
* the Item with which the record is associated.

Clicking on the expand button (ellipses) opens a drawer on the right side of the window with DataScribe metadata about the item, including the date created and any processing information such as whether it has been flagged as “needs review”.

### Sort and filter

### Batch record actions
Batch actions are available from a dropdown in the table header. They are:
* Edit all
* Edit selected (only available when at least one checkbox is selected)
* Delete all
* Delete selected (only available when at least one checkbox is selected)

Select one from the dropdown and click “go”

Edit actions take you to a new page with a series of fields in the main work area. A drawer on the right shows you which records you are editing. Edit options are as follows:
Needs review action: select from No Change, Needs review, does not need review.
Needs work action: select from No change, mark as needs work, mark as does not need work.

There are a series of actions for each field in the form, with a heading for the field title. Below the field title, you have the options:

* **Is missing action:** select from No change, Mark as missing, Mark as not missing.
* **Is illegible action:** select from No change, Mark as illegible, Mark as not illegible.
* **Edit values** is a checkbox. Anything you enter in the field below will not be applied unless you also check this box.
* And a field in which to input a **new value** for the field in the records.

For the delete actions, a drawer will open on the right side of the screen telling you the number of items which will be deleted. Nothing will be deleted unless you click the red Confirm Delete button. This action cannot be undone. To opt out of deleting the items, click the X in the upper right corner of the deletion drawer. To confirm delete, check the "Are you sure" checkbox and then click Confirm Delete

### Side drawer actions

On the right side of the window is a drawer with a series of actions:
* Lock action: a dropdown which limits which transcribers can edit a record. Options are:
   * No Change
   * Lock to me
   * Lock to a transcriber, with a list of transcriber users for this project
   * Lock to a reviewer, with a list of reviewers for this project
   * Lock to admin, with a list of admins for the Omeka S installation
* Submit action: a dropdown which allows a transcriber to indicate that the records for an item are ready for review. The only options are “No change” and “Submit for review”. This only becomes an action once you have created a record or somehow modified the item. 
* Review action (reviewers and admins only): a dropdown where reviewers can mark the item as approved or not approved.
* Priority action (reviewers and admins only): a dropdown where reviewers can mark the item as prioritized. 
* Transcriber notes: a place where transcribers can add notes on the item for the reviewers
* Reviewer notes: a place where reviewers can add notes on the items, for transcribers or other reviewers. 