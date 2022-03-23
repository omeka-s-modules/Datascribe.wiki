To create a new project, go to the DataScribe tab on the left-hand navigation of your Omeka S installation, under the heading modules. This will take you to the DataScribe dashboard. 

**Note** you must be a [supervisor or global administrator](https://omeka.org/s/docs/user-manual/admin/users/#roles-and-permissions) on the Omeka S installation in order to create a new DataScribe project.

Using the Actions dropdown in the upper right hand corner, select “Add new project”

This will take you to a new page with two tabs: Configuration and Users.

> [[/images/dsProject_addProject.png|New project page on the Configuration tab, no data yet entered]]

Under **Configuration** enter the Name of the DataScribe project (required) and a short description (optional). 

On the **Users** tab you can select from existing users from the installation; add them to the project by clicking on them in the drawer on the right side of the window. Once you have added a user, they will appear in a table in the main work area for the tab. You can use the dropdown menu in their row to assign them a user role, either transcriber or reviewer (see below for more information on user roles).

In the upper right-hand corner of the window is an eye icon which you can use to toggle the visibility of your project. If it is public (eye), then any logged-in user of the Omeka instance will be able to see your project. If it is private (eye with a slash through it), your project will only be visible to the users you have added and to [Global Administrator and Supervisor-level users](https://omeka.org/s/docs/user-manual/admin/users/#roles-and-permissions) of the Omeka installation.

To create the project, click Add in the upper right-hand corner of the window.

## User roles

There are two user roles in DataScribe:

* **Transcribers:** can create transcription records after locking an item to their account. They cannot review or approve records.
* **Reviewers:** can create transcription records, and can review and approve records and items created by others.

These roles do not correspond to Omeka S [user roles](https://omeka.org/s/docs/user-manual/admin/users/), however each user much exist as an Omeka S user in order to be added to a DataScribe project. Note that Omeka S [Global Admins](https://omeka.org/s/docs/user-manual/admin/users/#roles-and-permissions) have access to all projects even without a user role for that specific project.

If you are creating Omeka S user accounts for people who will *only* be transcribing in DataScribe, and not working with Omeka S, we recommend assigning them the Researcher level role in Omeka S. They will still be able to interact with  DataScribe once added to a project.

## Editing a project

You can add users and change the name or description of a project at any time using the "Edit project" button in the upper right corner when in the browse datasets view.

> [[/images/dsProject_edit.png|Header area of the project metadata and dataset browse view. A red arrow points to the Edit project button.]]