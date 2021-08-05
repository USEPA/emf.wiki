## Table of Contents

- [Getting Started](#getting-started)
- [Reference Pages](#reference-pages)
- [Background](#background)
- [Overview of EMF Core Functions and Accessibility Goals](#overview-of-emf-core-functions-and-accessibility-goals)
- [EMF Client Startup](#emf-client-startup)
- [Manage Datasets](#manage-datasets)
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
5) After launching the EMF Client, you'll need to register as a new user. For more information on this process, see [Section 2.3](https://cmascenter.org/emf/install/guide/#register-as-a-new-user-and-log-in) of the EMF User's Guide. ⚠️ TODO: create testing account with only core features enabled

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

⚠️ TODO: list what should initially be read by the screen reader to help in troubleshooting, should be either the login window or the notice about an upgrade being available

## Manage Datasets

The Dataset Manager window opens automatically when the EMF is launched and has initial focus. Otherwise, open the Manage menu (Alt+M), then select Datasets.

For this testing, we recommend viewing the dataset named "2011NEIv1_rwc_nonpoint_20130726". To find this dataset quickly, locate the text field labeled "Name Contains" and type in "2011NEIv1_rwc". Then use the pull-down menu labeled "Show Datasets of Type" to select All. The list of matching datasets will refresh and should show one dataset. Check the checkbox in the Select column to select the dataset for further actions.

Use the View button to open the Dataset Properties View window, which displays metadata about the dataset.

⚠️ TODO: brief description of each tab in Dataset Properties View

⚠️ TODO: walk through dataset import process, note differences in editing a dataset vs. viewing

## Manage Dataset Types

From the Manage menu (Alt+M), select Dataset Types to open the Dataset Type Manager window. The Dataset Type Manager window lists all the dataset types defined in the EMF.

Use the Filter Fields textbox to enter "Flat File 2010 Nonpoint" to restrict the list of dataset types. In the list of dataset types table, select the first row by checking the checkbox in the first column. Click the View button (Alt+V) to open the View Dataset Type window.

⚠️ TODO: describe View Dataset Type window

## Manage Sectors

From the Manage menu (Alt+M), select Sectors to open the Sector Manager window. The Sector Manager window lists all the sectors defined in the EMF.

⚠️ TODO: add info about viewing and editing sectors 

## Manage My Profile

From the Manage menu (Alt+M), select My Profile to open the Edit User window with your user information loaded.

⚠️ TODO: add info about Edit User window

## Admin Options

There are a few functions in EMF Core that only users with admin privileges can do.

Admins can remove datasets (Dataset Manager > Remove) that they are not the owner of. There's no difference in program behavior for an admin removing a dataset vs. a non-admin user removing a dataset that they own.

When editing a dataset's properties, on the Summary tab an admin can type in a name for a new project. Non-admin users only select from the list of already defined projects.

Admins can edit the metadata for any dataset version (Edit Data > Edit Version) while non-admins can only edit versions that they created.

In the Dataset Type manager, admins can create new dataset types, edit existing types, or remove a dataset type. Non-admins can only view existing dataset types.

When editing their user profile (Manage > My Profile), the Is Admin? checkbox is active for admin users.