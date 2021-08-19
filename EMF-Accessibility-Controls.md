## Introduction

The EMF Client is a graphical desktop application written in Java. This document focuses on accessibility options when running the EMF Client on Windows 10. The EMF Client aims to be usable solely with a keyboard (no mouse required) or using a screen reader.

For more information about the EMF, please see the [EMF User's Guide](https://cmascenter.org/cost/documentation/3.7/EMF%20User's%20Guide/).

## Screen Readers

The EMF Client has been tested with the screen readers [JAWS®](https://www.freedomscientific.com/products/software/jaws/) and [NVDA](https://www.nvaccess.org/download/). The Java Access Bridge is required for the EMF Client software to work with screen readers.

### Enabling the Java Access Bridge

Before launching the EMF Client Installer or the EMF Client, the Java Access Bridge needs to be enabled for Windows.

Open the Control Panel and click on the option labeled Ease of Access. Select "Optimize visual display". Scroll to the bottom of the screen and find the checkbox Enable Java Access Bridge. Check the box and hit OK.

## Main Menus

Access the main menus using the Alt key plus the underlined letter.

* File: Alt+F
* Manage: Alt+M
* Window: Alt+W
* Tools: Alt+T
* Help: Alt+H

Within a menu, use the Up and Down arrow keys to move up and down the list. Hit Enter or Space to open the selected item. When a menu is opened, use the Left and Right arrow keys to switch between menus. Hit Esc to close the menu without selecting anything.

## Window Navigation

Within a window, use the Tab key to cycle through the various buttons and fields. Shift+Tab reverses the order that the buttons and fields are traversed. For text areas where pressing Tab enters the tab character, use Ctrl+Tab to switch to the next element.

### Buttons
To activate the currently selected button, hit Space. Buttons with underlined letters can be directly activated using Alt+[letter]. For instance, in many windows, Alt+L will activate the Close button.

### Pull-down menus
To see the list of options for a pull-down menu, use the Down arrow key to open up the list, then use the Up and Down arrow keys to scroll through the list. Hit the Enter key or Spacebar to select the highlighted item.

### Checkboxes
Use the Spacebar to check or uncheck the selected checkbox.

### Tables
Use the arrow keys to move between rows and columns in the table. To exit the table and select the next UI element, hit Ctrl+Tab. Check or uncheck checkboxes with Space.

For tables with editable cells, use the Escape key to start and stop editing a cell.

The Home and End keys jump to the first and last column in the current row. Ctrl+Home and Ctrl+End jump to the first and last row of the current column. PgUp and PgDn move up and down the rows in chunks; Ctrl+PgUp and Ctrl+PgDn move left and right in chunks.

### Tabs
To switch between tabs, use the Left and Right arrow keys when a tab is selected.

### Tooltips
Press Ctrl+F1 to bring up the tooltip for a control. Press Esc to hide the tooltip.

## Window Controls

### Moving the window
Press Ctrl+F7, then use the arrow keys to move the window.

### Resizing the window
Press Ctrl+F8, then use the arrow keys to make the window larger. Hold down the Shift key, then use the arrow keys to make the window smaller.

### Close the window
Ctrl+F4

### Minimize the window
Ctrl+F9. To re-open the window, use the Window menu (Alt+W) and select the window.

### Maximize the window
Ctrl+F10

## Other

### Auto-fill username
To avoid having to enter the EMF login username each time the EMF Client is launched, the username can be added to the EMFPrefs.txt file, located in the C:\Users\username\ directory. Edit the file and add an entry like:

```
user.name=username
```