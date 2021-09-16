## Table of Contents

- [Getting Started](#getting-started)
- [Reference Pages](#reference-pages)
- [Background](#background)
- [Overview of EMF Core Functions and Accessibility Goals](#overview-of-emf-core-functions-and-accessibility-goals)
- [EMF Client Startup](#emf-client-startup)
- [Manage Datasets](#manage-datasets)
- [Import and Edit a Dataset](#import-and-edit-a-dataset)
- [Manage Dataset Types](#manage-dataset-types)
- [Manage Sectors](#manage-sectors)
- [Manage My Profile](#manage-my-profile)
- [Admin Options](#admin-options)

## Getting Started

The EMF Client is a graphical desktop application written in Java. For testing, the EMF Client should be installed and run on Windows 10. Here are the steps to getting the EMF Client program installed:

1) When running the EMF Client, you must be connected to EPA's network, so that the EMF Client can communicate with an EPA-hosted server.
2) Make sure Java 8 or higher is installed. If you're not sure if Java is installed on your computer or what version you have, follow [these instructions](https://www.java.com/en/download/help/version_manual.html) to locate the Java Control Panel. If you need to install Java, download it from https://java.com/en/download/windows_offline.jsp and follow the instructions in the installer program. You will need Administrator privileges to install Java.
3) If you're using a screen reader (JAWS or NVDA), the Java Access Bridge must be enabled in Windows. Open the Control Panel (not Settings) and click on the option labeled Ease of Access. Select "Optimize visual display". Scroll to the bottom of the screen and find the checkbox Enable Java Access Bridge. Check the box and hit OK.
4) Follow the [installation instructions for EPA users](https://cmascenter.org/emf/install/).
5) After launching the EMF Client, log in with the username "accessibility".

For details on accessibility controls in the EMF Client, including keyboard shortcuts, please see the [EMF Accessibility Controls](https://github.com/USEPA-OAQPS/emf/wiki/EMF-Accessibility-Controls) guide.

## Reference Pages

- [EMF Client Installation Instructions](https://cmascenter.org/emf/install/)
- [EMF Accessibility Controls](https://github.com/USEPA-OAQPS/emf/wiki/EMF-Accessibility-Controls)
- [EMF Core User's Guide](https://cmascenter.org/emf/install/guide/)

## Background

### What are datasets?

Emissions inventories, reference data, and other types of data files are imported into the EMF and stored as datasets. A dataset encompasses both the data itself as well as various dataset properties (metadata) such as the time period covered by the dataset and geographic extent of the dataset. Changes to a dataset are tracked as dataset revisions. Multiple versions of the data for a dataset can be stored in the EMF.

### What are dataset types?

Each dataset has a dataset type. The dataset type describes the format of the dataset’s data. For example, the dataset type for an ORL Point Inventory (PTINV) defines the various data fields of the inventory file such as FIPS code, SCC code, pollutant name, and annual emissions value. A different dataset type like Spatial Surrogates (A/MGPRO) defines the fields in the corresponding file: surrogate code, FIPS code, grid cell, and surrogate fraction.

### What are sectors?

Many different sources contribute to a complete emissions inventory, including power plants, vehicles driving on roads, factories, wild fires, etc. Sectors are used to group related emissions. Some examples of sectors:

Sector Name | Description
-- | --
airports | Aircraft and ground support equipment
ag | Agriculture
rail | Locomotives
onroad | Vehicles driving on roads
ptegu | Electric generating units (EGUs)

Part of a dataset's metadata is the sector.

### What are some key interface concepts in the EMF Client?

- Viewing items vs. editing items. See [Section 2.6.1](https://cmascenter.org/emf/install/guide/#viewing-vs.editing)
- The Sort-Filter-Select Table. This is a special table used throughout the EMF Client when displaying lists of data that allows sorting, filtering, and selection. See [Section 2.6.6](https://cmascenter.org/emf/install/guide/#sec:sfs_table_section)
- The Status Window. This is a permanent window in the EMF Client that shows status updates for various tasks. See [Section 2.6.5](https://cmascenter.org/emf/install/guide/#sec:status_window_section)

## Overview of EMF Core Functions and Accessibility Goals

- Manage Datasets: view and edit dataset metadata and data (more info in [Section 3.3](https://cmascenter.org/emf/install/guide/#the-dataset-manager) of the EMF User's Guide)
- Manage Dataset Types: view dataset types (more info in [Section 3.2](https://cmascenter.org/emf/install/guide#sec:dataset_types_section))
- Manage Sectors: view and edit dataset sectors
- Manage My Profile: update your contact information or change your password (more info in [Section 2.4](https://cmascenter.org/emf/install/guide#update-your-profile))
- Import Datasets: create new datasets by importing files (more info in [Section 3.9](https://cmascenter.org/emf/install/guide#sec:importing_datasets_section))

The core functions of the EMF Client (listed above) should be usable solely with a keyboard (no mouse required) or using a screen reader. The EMF Client program doesn't play any sounds, display images (other than icons), or display animations.

## EMF Client Startup

When the EMF Client first starts up, either the login window will be displayed or a notice about an available upgrade. For the login window, the screen reader should read the window's title "Login to EMF" followed by the version number, e.g. v3.9.1 - 06/07/2021. The first field of the login window is labeled EMF Username.

The upgrade notice is a dialog with the title "Warning", and the screen reader should automatically read the text of the message "An updated version of the EMF client exists...". The dialog has two options, a Yes button and a No button.

## Manage Datasets

The Dataset Manager window opens automatically when the EMF is launched and has initial focus. Otherwise, open the Manage menu (Alt+M), then select Datasets.

For this testing, we recommend viewing the dataset named "2011NEIv1_rwc_nonpoint_20130726". To find this dataset quickly, locate the text field labeled "Name Contains" and type in "2011NEIv1_rwc". Then use the pull-down menu labeled "Show Datasets of Type" to select All. The list of matching datasets will refresh and should show one dataset. Check the checkbox in the Select column to select the dataset for further actions.

Use the View button to open the Dataset Properties View window, which displays metadata about the dataset. The Dataset Properties window is divided into 8 tabs, described below.

### Summary Tab

The Summary tab displays high-level properties about the dataset and is divided into three panels. The top panel shows the dataset's name, a description, an optional project, the user who created the dataset, and the dataset type. The bottom left panel shows more optional properties for the dataset: the time period the dataset covers (start and end times), a temporal resolution for the dataset, the sector, region, and country. The bottom right panel shows the status of the dataset, when it was last modified, when it was last accessed, when it was created, the dataset's intended use, and the default version of the dataset.

### Data Tab

The Data tab provides access to the actual data stored for the dataset. Each version of the dataset is listed in a table. Select a version of the dataset and use the View button to view the raw data in the Data Viewer window.

The Data Viewer window uses a large table to show the data stored for the dataset. The columns are dynamic based on the dataset's type. For instance, a dataset may have a REGION_CD column which is the region code (identifies the state and county) for the data record.

The Data Viewer window has controls near the top of the window for changing how the data records are sorted (Sort Order) and for matching particular records in the dataset (Row Filter). In the top right corner are controls for moving to different batches of records.

### Keywords

The Keywords tab shows additional types of metadata not found on the Summary tab; this metadata is stored as keyword-value pairs. This tab has two panels. The top panel is a table listing keywords and values that apply to the dataset type. The bottom panel is a table listing keywords that are specific to this dataset.

### Notes

The Notes tab shows comments that users have made about the dataset and questions they may have. Each note is a row in the notes table. Select a note and use the View button to see all the details of the note.

### Revisions

The Revisions tab shows the revisions that have been made to the dataset's data. Each revision is a row in the revisions table. Select a revision and use the View button to see all the details of the revision.

### History

The History tab shows the export history for the dataset. Each export record is a row in the history table.

### Sources

The Sources tab shows where the data came from and where it is stored in the database. Each database table is a row in the table.

### QA Tab

The QA tab shows QA steps that have been run using the dataset. The EMF allows you to perform various types of analyses on a dataset or set of datasets. For example, you can summarize the data by different aspects such as geographic region like county or state, SCC code, pollutant, or facility ID. You can also compare or sum multiple datasets. Running an analysis like this is called a QA step. Select a QA step and use the View button to see the details of the QA step.

### Export

To export the dataset as a text file, click the Export button in the bottom right corner of the Dataset Properties View window. In the Export window, check the checkbox labeled "Download files to local machine?". Select the Export button to start the export and download process. The Status window will show progress messages as the dataset is exported. Then the Downloads window will show the progress of the file download. To locate the file on your computer, select the "Go to Folder" button in the Downloads window to open a Windows Explorer window showing the downloaded file.

If you don't select "Download files to local machine?", set the folder to /data/oaqps_tmp/import_export to ensure that permissions are appropriate.

## Import and Edit a Dataset

To test dataset editing, you can import your own dataset which you can safely make edits to. Start by downloading the raw data file [accessibility_testing_2011NEIv1_rwc_nonpoint.csv](https://cmascenter.org/emf/install/guide/accessibility_testing_2011NEIv1_rwc_nonpoint.csv).

To create your new dataset, open the File menu, then select Import. For the Dataset Type, choose "Flat File 2010 Nonpoint". Click the Browse button (Alt+B) and switch to the Local tab. Browse to find the sample data file and click Upload (Alt+U) to upload the file to the EMF server. The status of the upload is shown at the bottom of the Browse window. Once the upload is complete, select OK to close the Browse window.

Back in the Import Datasets window, select Import to begin the import process. Check the Status window for progress messages regarding the dataset import. Once the import is complete, you should see the status message "Completed import of accessibility_testing_2011NEIv1_rwc_nonpoint..."

In the Dataset Manager window, locate your newly added dataset: in the "Name Contains" field, enter "accessibility" and make sure "Show Datasets of Type" is set to All. To edit the metadata associated with your dataset, check the checkbox in the Select column and select Edit Properties. The Dataset Properties Editor window is very similar to the Dataset Properties View window, using the same 8 tabs.

To edit the data of your dataset, select the Edit Data button in the Dataset Manager window. In the Dataset Versions Editor window, select New Version to create a new, editable version of the dataset. In the "Create a new Version" dialog, enter a Name for the version, such as "testing", and set the Base Version to "Initial Version (0)". Select OK to create the new version. Back in the Dataset versions Editor window, select the new version by checking the checkbox in the Select column. Then select the Edit Data button to open the Data Editor window.

## Manage Dataset Types

From the Manage menu (Alt+M), select Dataset Types to open the Dataset Type Manager window. The Dataset Type Manager window lists all the dataset types defined in the EMF.

Use the Filter Fields textbox to enter "Flat File 2010 Nonpoint" to restrict the list of dataset types. In the list of dataset types table, select the first row by checking the checkbox in the first column. Click the View button (Alt+V) to open the View Dataset Type window.

The View Dataset Type window shows details about the selected dataset type, including the name, a description, who created the dataset type, and when the type was created and last modified. In the middle of the window is a table labeled File Format; this table lists the columns of the raw data for this dataset type.

Below the File Format table is the Keywords table which lists keyword/value pairs for the dataset type. The last table in the window, QA Step Templates, lists QA steps that can be applied to datasets using this dataset type. To view the details of a QA Step Template, select the checkbox in the first column and then use the View button.

## Manage Sectors

From the Manage menu (Alt+M), select Sectors to open the Sector Manager window. The Sector Manager window lists all the sectors defined in the EMF. To view the details of a sector, check the checkbox in the first column and use the View button to open the View Sector window.

## Manage My Profile

From the Manage menu (Alt+M), select My Profile to open the Edit User window with your user information loaded. The Edit User window is divided into several panels. In the top left is the Profile panel where you can edit your name, affiliation, phone number, and email address. Below the Profile panel is the Login panel where you can change your password. The remaining options in the Edit User window are for customizing which features and dataset types are displayed in the EMF.

## Admin Options

There are a few functions in EMF Core that only users with admin privileges can do.

Admins can remove datasets (Dataset Manager > Remove) that they are not the owner of. There's no difference in program behavior for an admin removing a dataset vs. a non-admin user removing a dataset that they own.

When editing a dataset's properties, on the Summary tab an admin can type in a name for a new project. Non-admin users only select from the list of already defined projects.

Admins can edit the metadata for any dataset version (Edit Data > Edit Version) while non-admins can only edit versions that they created.

In the Dataset Type manager, admins can create new dataset types, edit existing types, or remove a dataset type. Non-admins can only view existing dataset types.

When editing their user profile (Manage > My Profile), the Is Admin? checkbox is active for admin users.
