# GSIP 139 - GeoServer Resource Browser GUI

## Overview

### Proposed By

Niels Charlier

### Assigned to Release

This proposal is for GeoServer 2.10.0 and later

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

Some configuration resources cannot be manipulated in using either the GUI, REST or both. Normally people can edit, add and delete files in the data directory through the file system directly. This is not possible with the jdbcstore. Users must be able to manipulate a non file-based resource store directory. There is already a REST API for this purpose, but we'd like a GUI option as well.

### Description

The main page is the resource browser with roughly the following visual structure:
![](resourcegui/browser.png)

* The buttons _move/rename_ and copy are only enabled if a resource has been selected in the right panel. The _download_ button is only enabled if a resource that is not a directory has been selected. The _edit_ button is only enabled if a resource of a text based mime type has been selected (mime type to be detected from extension then content).
* Clicking the download button will start the download of the selected file.
* _Upload_, _move/rename_, _copy_ and _new_ will open a pop-up window, with the following visual structures:
![](resourcegui/uploadrename.png)
![](resourcegui/copycreate.png)

* The 'directory' form fields will be initialised with the current directory selected in the left panel. The _..._ buttons will display another pop-up window that looks identical to the file chooser but shows resources instead of files, in which users can select a directory.  A new directory can be created by typing the appropriate path.
* In the case of _rename/move_ and _copy_, the 'name' form field will automatically be initialised with the current name, in the case of 'Create new Resource' it will be empty. On uploading, the name of the file on the local system is used. 
* All fields are required. 
* On clicking _Cancel_ the user is returned to the resource browser and the action is cancelled. On clicking _OK_ the user is returned to the resource browser after the action is performed, except in the case of 'Create new Resource'. The selected directory in the resource browser is preserved.

* The _edit_ as well as the _new_ button will lead to a plain text file editor with roughly the following visual structure:

![](resourcegui/edit.png).

* On clicking _save_, the resource is saved with new contents provided in the text editor.
* The _Close_ button will return the user back to the resource browser (with selected directory preserved). However, if the file has been modified and not yet saved, a pop-up window will be displayed that gives the user the chance to save the resource or cancel closing it.

### Backwards Compatibility

not applicable.

## Voting

Project Steering Committee:

* Alessio Fabiani
* Andrea Aime
* Ben Caradoc-Davies
* Christian Mueller
* Ian Turton
* Jody Garnett
* Jukka Rahkonen
* Kevin Smith
* Simone Giannecchini

Committers:

* 

## Links
