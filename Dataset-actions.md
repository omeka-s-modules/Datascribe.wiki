Dataset actions are available from the dataset page. The Browse and Edit buttons are always visible; other options are available from the "more actions" dropdown.

## Browse toggle

Depending on what your current browse view is, this will either display as “Browse records” or “Browse items”. Use this to toggle between the two views.

## Edit dataset

Editing the dataset presents you with a page  two tabs: General and Form Builder.

The General options are the same as when you created the dataset, allowing you to edit the name, description, guidelines, and select which item set to use.

The Form Builder tab allows you to [add or edit the form for your dataset](Dataset-forms.md)

## Sync dataset

Syncing updates the dataset with the information from the items in the item set. You should synchronize periodically, any time items are added or removed from the item set. Be aware that any items which have been removed from the Omeka S item set _will be deleted_ from the DataScribe dataset, along with any records which have been created for those items.

Syncing does not send any information from DataScribe to Omeka S.

## Validate dataset

Running the validation checks input in the records against settings you have in the form builder. For example, checking whether required fields are filled, whether numbers match the required format, and against any regular expressions you may have implemented.

Once you have run the validation, records with invalid values will be marked with a red alert, or exclamation point, on their browse rows. You will be able to filter by items and records “with values marked as invalid” in order to find them more quickly.

You should validate periodically, after fields are added to the form, after field validation rules change, and before exporting the dataset.

## Export dataset

Export this dataset to a CSV file. Note that the file will only include records from approved items. Any invalid values will be given as “null” in the CSV. Running an export will overwrite any previous export file.

Exported files are stored in the Omeka install. They are made available in the Dataset metadata drawer, at the bottom of the page, under the heading “Export file.”

> [[/images/DsDataset_Export1.png|Dataset information drawer scrolled to the bottom to show the Export File link. A red arrow points to the link.]]

You will need to download the file in order to open it or save it locally; the link functions as a direct link to the file, and will either download or open when you click on it depending on your browser settings.

An exported csv will have three columns in addition to the data created in the dataset form:

* DataScribe item number: item number in the DataScribe dataset. Does not correspond to Omeka S item number.
* DataScribe Record number: record number for that record in DataScribe. Record numbers are assigned across DataScribe as a whole, so an item may not have sequential record numbers.
* DataScribe Record Position: order of records within an item. If the insert before/after option has been used when editing or creating a record, the position number sequence may not match the record number sequence. For example, the records with positions 1, 2, 3, 4 could have record numbers 1, 3, 2, 4.
