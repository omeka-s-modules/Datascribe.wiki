---
Title: Managing Projects
---

Projects are made up of a dataset or group of datasets. DataScribe can support multiple projects in a single Omeka S installation, allowing for different users to create and manage different transcription efforts.

## Add a new project

To create a new project, go to the DataScribe tab on the left-hand navigation of your Omeka S installation, under the heading modules. This will take you to the DataScribe dashboard. **Note** you must be a [supervisor or global administrator](https://omeka.org/s/docs/user-manual/admin/users/#roles-and-permissions) on the Omeka S installation in order to create a new DataScribe project.

Click the button in the upper right corner of the browser window which says "Add new project"

This will take you to a "New project" page with two tabs: Configuration and Users.

> [[/images/dsProject_addProject.png|New project page on the Configuration tab, no data yet entered]]

Under **Configuration** enter the Name of the DataScribe project (required) and a short description (optional).

On the **Users** tab you can add existing Omeka S users to the project.

To add a user to the project, click on their name in the drawer on the right side of the window. Once you have added a user, they will appear in a table in the main work area for the tab. You can use the dropdown menu in their row to assign them a [user role](#user-roles), either transcriber or reviewer (see below for more information on user roles). Make sure to add yourself.

> [[/images/dsProject_addProject.png|New project page on the User tab. The right hand sidebar has a closed alphabetical dropdown menu.]]

In the upper right-hand corner of the window is an eye icon which you can use to toggle the visibility of your project. If it is public (eye), then any logged-in user of the Omeka instance will be able to see your project. If it is private (eye with a slash through it), your project will only be visible to the users you have added and to [Global Administrator and Supervisor-level users](https://omeka.org/s/docs/user-manual/admin/users/#roles-and-permissions) of the Omeka installation.

To create the project, click Add in the upper right-hand corner of the window.

## Editing a project

You can add users and change the name or description of a project at any time using the "Edit project" button in the upper right corner when in the browse datasets view, or using the pencil icon from the browse projects view.

> [[/images/dsProject_edit.png|Header area of the project metadata and dataset browse view. A red arrow points to the Edit project button.]]

## Users

Adding a user to the project gives them access to all of the datasets in the project. You will need to **add yourself** as a user in order to create and interact with datasets.

### User roles

There are two user roles in DataScribe:

* **Transcribers:** can create transcription records after locking an item to their account. They cannot review or approve records.
* **Reviewers:** can create transcription records, and can review and approve records and items created by others.

These roles do not correspond to Omeka S [user roles](https://omeka.org/s/docs/user-manual/admin/users/), however each user must exist as an Omeka S user in order to be added to a DataScribe project.

If you are creating Omeka S user accounts for people who will *only* be transcribing in DataScribe, and not working with Omeka S, we recommend assigning them the Researcher level role in Omeka S. They will still be able to interact with  DataScribe once added to a project.

*Note:* Omeka S [Global Admins](https://omeka.org/s/docs/user-manual/admin/users/#roles-and-permissions) have access to all projects even without a user role for that specific project.

### Deleting Users

To remove a user from the project, find them in the list of users. Click the trash can icon for their row in the list and click save.

> [[/images/dsProject_deleteUsers.png|Users tab with two users, Jim and Megan, with their emails redacted. A blue arrow points to the trash can icon to delete a user.]]

**Note!** If you are removing users from the Omeka S installation as well as the project, you **must** remove them from the DataScribe Project **before** you delete them from Omeka S. If you delete a user from Omeka S before you have removed them from the project, it will break your ability to add or remove users from the project.

## Browse projects

The browse projects page is located at `admin/datascribe/project` in your Omeka S installation and can be accessed by clicking the word "Projects" in any page wayfinding (for example, "Dashboard > Projects > Dataset").

The page has a table of all projects in DataScribe. There are columns for the project's title, creator (Omeka username), and date created. Click the ellipses (three dots) icon to open a drawer on the right side of the browser window with the project's metadata. Click the pencil icon to edit the project.

> [[/images/dsProject_browse.png|Browse table with two projects, side drawer open to display metadata about one of the projects]]

Above the table of projects are pagination and sort buttons, and a total project count. Use the right and left arrows to move through the pages in order. You can sort the projects in ascending or descending order by date created or project name.
