In order to transcribe items in a dataset, you must build a form for the dataset.

 You may find it useful to have a reference image or outline of the data you're collecting when you build the form. 

## Create the form 

Use the action menu in the upper right corner to select “edit dataset,” which will take you to the Edit page. The edit page has two tabs, a general tab where you can edit the information you entered when adding the dataset. The second tab is where you build the form for the dataset. 

On the Form Builder tab, you will see a drawer on the right with options for building the form. At the top of the drawer is a “Save Progress” button. Use this at any time to save your progress without reloading the page. If you click the Save button in the upper right corner of the window (not in the drawer) your progress will be saved but you will be directed back to the dataset. 

DataScribe has the following options on the form builder: Checkbox, Date, DateTime, Number, Radio, Select, Text, Textarea, and Time. Use the plus button to add a field of the desired kind to the form.

Once you have multiple fields in the form, you can rearrange them using the up and down arrows to shift a property up or down one level. You can also drag and drop fields into a new order using the three-lined handle on the far left of each field. You can have as many fields in a form as you need to capture the information in your dataset.

## Form options:
Every field type in the form has the same four initial options:

* Field name (required): will display for transcribers
* Field description: will display for transcribers
* Field is primary: checkbox to set whether this is the primary field, ie the field by which the record is identified.
    * A form can only have one primary field.
* Field is required: checkbox. 
    * Note that if a field is marked as required and is left blank by a transcriber, it will be marked as invalid.

Some fields allow you to use regular expressions (RegEx) to validate field entry. To learn how RegEx works, see [this Programming Historian tutorial](https://programminghistorian.org/en/lessons/understanding-regular-expressions) and [RegEx 101](https://regex101.com). The module uses the RegEx library associated with Laminas.

In addition to these standard options, each field type has its own options.

### Checkbox
This creates a checkbox for the form 

Options are:
* Field name (required): the name of the field will display in the transcription form.
* Field description: will display for transcribers
* Field is primary: checkbox to set whether this is the primary field, ie the field by which the record is identified.
* Field is required: checkbox. 
    * Note that if a field is marked as required and is left blank by a transcriber, it will be marked as invalid.
* Checked value: use this to set how this information exports. Defaults to 1.
* Unchecked value: set how this information exports. Defaults to 0. 
* Checked by default: checkbox
* Checkbox label: set the label for the checkbox (separate from the field name)

> [[/images/dsForm_checkbox.png|Empty checkbox field block]]

The image below shows a checkbox in action from the transcriber's perspective. The field name is "Pastor's Residence" and the description is "check only if there is a residence...". The label for the checkbox is "Yes." The checked and unchecked values are not visible to the transcriber.

> [[/images/dsForm_checkboxExample.png|Checkbox block in a transcription form, as described]]

### Date
Create a date field (using the Gregorian calendar) which will be exported in [ISO 8601 date format](https://en.wikipedia.org/wiki/ISO_8601). 

Options are:

* Field name (required): will display for transcribers
* Field description: will display for transcribers when they are doing data entry.
* Field is primary: checkbox to set whether this is the primary field, ie the field by which the record is identified.
* Field is required: checkbox. 
    * Note that if a field is marked as required and is left blank by a transcriber, it will be marked as invalid.
* Minimum year: Set the earliest year which a transcriber can select from the dropdown. Enter a four digit year (YYYY)
    * If left blank, this will default in the transcription view to 100 years before the present year. If you want to set a range longer than that, you *must* enter a minumum year.
* Maximum year: Set the latest year which a transcriber can select. Enter a four digit year (YYYY). 
    * If left blank, this will default to the present year, regardless of the minimum year.
* Default year: set a default year for entry. 
    * The year selection is a dropdown, so if you have a very 
* Default month (optional): select from a dropdown of months.
* Default day (optional): select from a dropdown of days. 

> [[/images/dsForm_date.png|Empty date field block]]

In the example below, the field name is simply "Date". The yellow asterisk next to the field name indicates that this is the primary field for this form. The year and month dropdowns have already been selected to 1800 and August. Note that the month dropdown uses the full written name of the month - "August" - rather than a short form like "08" or "Aug". The number selection option is open, showing the dates in order starting with 01.

> [[/images/dsForm_dateExample.png|Date field block in a transcription form, as described.]]

---

### DateTime
Create  a field with both date and time entry options.  As with the Date option, all dates are will be exported in [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601) using the Gregorian calendar. Transcribers select from a dropdown for the year, month, day, and hour, minute, and second. 

Options are:
* Field name (required): will display for transcribers
* Field description: will display for transcribers when they are doing data entry.
* Field is primary: checkbox to set whether this is the primary field, ie the field by which the record is identified.
* Field is required: checkbox. 
    * Note that if a field is marked as required and is left blank by a transcriber, it will be marked as invalid.
* Minimum year: enter the minimum year in four digit format (YYYY). 
    * If left blank, this will default in the transcription view to 100 years before the present year. If you want to set a range longer than that, you *must* enter a minumum year.
* Maximum year: set the latest year a transcriber can select. If left blank, this will default to the present year.
* Default year: set a default year for entry. 
    * Years appear as dropdowns; you can place this at the start or in the middle of your time span. Not required.
* Default month (optional): select from a dropdown of months.
* Default day (optional): select from a dropdown of days. 
* Default hour: select from a dropdown, 1-23
* Default minute: select from a dropdown (00-59)
* Default second: select from a dropdown (00-59)

> [[/images/dsForm_dateTime.png|Empty date-time field block]]

In the example below, the field name is "Start time" and the description explains that time should be entered to the hour and minute, with the second included only if known. The year, month, day, and hour inputs have been selected to display 1950 April 08, hour 19. Note that the hour dropdown is in 24-hour time, not an am/pm display. 

> [[/images/dsForm_dateTimeExample.png|Date-time block in a transcription form, as described]]

---

### Number 
This field only allows numeric data - users must enter numerals (1,2,3) not typed descriptions of numbers. 

Options are:
* Field name (required): will display for transcribers
* Field description: will display for transcribers when they are doing data entry.
* Field is primary: checkbox to set whether this is the primary field, ie the field by which the record is identified.
* Field is required: checkbox. 
    * Note that if a field is marked as required and is left blank by a transcriber, it will be marked as invalid.
* Minimum value: sets the minimum allowed value for this field.
* Maximum value: sets the maximum allowed value for this field.
* Stepping interval: sets the interval to which any entered data must adhere.
* Placeholder: example value to display when the field is empty.
* Regex pattern: set a regular expression pattern which the field input must match. 
* Default value: set a default value for the field
* Number input label: changes the label of the field.
* Datalist: displays recommended options.

> [[/images/dsForm_number.png|Number block on a form building page with no input in any of the fields]]

The image below shows a number input on the transcription form. The field name is "Pounds" and the description is "first of three columns on right". The number field will only allow entry of numerals ("1") not numbers written as words ("one"). Clicking on the up or down arrows on the right of the number field will step up or down in the interval defined in the settings for this block.

> [[/images/dsForm_numberExample.png|Image as described]]

---

### Radio 
Create a set of radio buttons with options from which transcribers can select a single response. 

Options are:
* Field name (required): will display for transcribers
* Field description: will display for transcribers when they are doing data entry.
* Field is primary: checkbox to set whether this is the primary field, ie the field by which the record is identified.
* Field is required: checkbox. 
    * Note that if a field is marked as required and is left blank by a transcriber, it will be marked as invalid.
* Selection label: add a label for the radio button array.
* Options: enter the label text for the radio buttons. 
    * Each option must be on a new line in the text area.
* Default value: must match one of the options entered in the options field.

This image shows a radio block with entries in the options field to show that each option must be on a new line.

> [[/images/dsForm_radio.png|Radio block on a form building page. The field name is "Transaction type" and the options field has two entries, "Debit (dr)" and "Contra (cr)".]]

This image shows the transcriber's view of the above radio field. The field name is Transaction type, with a description of "Dr or Contra (Cr)". Each line in the options table appears as a separate radio button: "Debit (dr)" or "Contra (cr)" with the additional option of "No selection" set as active. 

> [[/images/dsForm_radioExample.png|Radio block in transcription view, as described]]

When there are more options than can fit on one line for the transcription view, the radio block will wrap buttons (see the Select example for more information). 

### Select
Create a dropdown with options for transcribers to choose from, created by the form builder.

Options are:
* Field name (required): will display for transcribers
* Field description: will display for transcribers
* Field is primary: checkbox to set whether this is the primary field, ie the field by which the record is identified.
* Field is required: checkbox. 
    * Note that if a field is marked as required and is left blank by a transcriber, it will be marked as invalid.
* Selection label: Changes the label for the dropdown menu. If nothing is entered, the dropdown is labeled with "Select."
* Options: enter the text for each choice to appear in the dropdown. 
    * Each option must be on a new line in the text area.
* Default value: must match one of the above options.

> [[/images/dsForm_select.png|Select block on a form  building page with no input in any of the fields]]

In this example, the field name is Transaction type and the yellow asterisk next to the name indicates that it is a required field. The description is "Debit (dr) or Credit." The select label has not been changed, so the menu is just called "select". The dropdown menu is open and shows the default option "No selection" along with options to select Debit or Credit.

> [[/images/dsForm_selectExample.png|Image as described]]

Select and Radio have similar functions; the select dropdown will not allow transcribers to set more than one option using keyboard commands. The Select block may be preferable when there are a large number of options to list. In this example, the Radio and Select blocks have the same options. The Radio block has wrapped to show all eight radio buttons, while the Select block remains a basic dropdown regardless of the number of options.

> [[/images/dsForm_radioSelectCompare.png|Radio and Select blocks stacked in that order. The Radio block has options labeled with the written numbers One through Eight, displayed over two lines. The Select block dropdown is set to "No selection". ]]

---

### Text
Create a field for a single line of text.

Options are:
* Field name (required): will display for transcribers
* Field description: will display for transcribers
* Field is primary: checkbox to set whether this is the primary field, ie the field by which the record is identified.
    * A form can only have one primary field.
* Field is required: checkbox. 
    * Note that if a field is marked as required and is left blank by a transcriber, it will be marked as invalid.
* Minimum length: sets the minimum number of characters for this field.
* Maximum length: sets the maximum number of characters for this field.
* Placeholder: example value to display when the field is empty.
* Regex pattern: set a regular expression pattern which the field input must match. 
* Default value: set a default value for the field
* Text input label: changes the display label for the field.
* Datalist: displays recommended options

> [[/images/dsForm_text.png|Image as described]]

### Textarea
Create a field with space for multiple lines of text.

Options are:
* Field name (required): will display for transcribers
* Field description: will display for transcribers
* Field is primary: checkbox to set whether this is the primary field, ie the field by which the record is identified.
* Field is required: checkbox. 
    * Note that if a field is marked as required and is left blank by a transcriber, it will be marked as invalid.
* Rows: set the number of  visible rows for text
* Minimum length: sets the minimum number of characters for this field.
* Maximum length: sets the maximum number of characters for this field.
* Placeholder: example value to display when the field is empty.
* Regex pattern: set a regular expression pattern which the field input must match. 
* Default value: set a default value for the field
* Textarea label: changes the display label for the field.

> [[/images/dsForm_textarea.png|Image as described]]

### Time
Create a field which allows entry of time data (no date)

Options are:
* Field name (required): will display for transcribers
* Field description: will display for transcribers
* Field is primary: checkbox to set whether this is the primary field, ie the field by which the record is identified.
* Field is required: checkbox. 
    * Note that if a field is marked as required and is left blank by a transcriber, it will be marked as invalid. 
* Default hour: select from a dropdown, 1-23
* Default minute: select from a dropdown (00-59)
* Default second: select from a dropdown (00-59)

## Long forms
If your form will have more than 75 fields, you will need to increase the default setting for `max_input_vars` of the PHP on your server. You may need to ask a systems administrator to do this for you. If you are using Reclaim or other hosting companies which use CPanel, you may be able to do this yourself by [following these instructions](https://community.reclaimhosting.com/t/working-with-the-multiphp-ini-editor/3259). 

## View dataset
To view a dataset, go to the project of which it is a part. The project has a table of all datasets, the dataset’s title, creator, and date created. Clicking on the ellipses (three dots) in a dataset’s row will show you the metadata for that dataset. Clicking its title takes you to the items in the dataset. 


