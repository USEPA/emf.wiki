## Overview of EMF Core Functions

- Manage Datasets: view and edit dataset metadata and data
- Manage Dataset Types: view dataset types
- Manage Sectors: view and edit dataset sectors
- Manage My Profile: update your contact information or change your password
- Import Datasets: create new datasets by importing files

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

## EMF Client Startup

TODO: list what should initially be read by the screen reader to help in troubleshooting, should be either the login window or the notice about an upgrade being available

## Manage Datasets

The Dataset Manager window opens automatically when the EMF is launched and has initial focus. Otherwise, open the Manage menu (Alt+M), then select Datasets. Use the pull-down menu labeled "Show Datasets of Type" to select the dataset type "Flat File 2010 Nonpoint".

TODO: identify a dataset to use for testing

TODO: view dataset, review the 8 tabs of the Dataset Properties View window

## Manage Dataset Types

From the Manage menu (Alt+M), select Dataset Types to open the Dataset Type Manager window. The Dataset Type Manager window lists all the dataset types defined in the EMF.

Use the Filter Fields textbox to enter "Flat File 2010 Nonpoint" to restrict the list of dataset types. In the list of dataset types table, select the first row by checking the checkbox in the first column. Click the View button (Alt+V) to open the View Dataset Type window.

## Manage Sectors

From the Manage menu (Alt+M), select Sectors to open the Sector Manager window. The Sector Manager window lists all the sectors defined in the EMF.

## Manage My Profile

From the Manage menu (Alt+M), select My Profile to open the Edit User window with your user information loaded.

## Admin Options