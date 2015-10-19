# GSIP 135 - Setting of default data store

## Overview

Change how default stores are set to allow for users to set the default store manually. The goal is for the Importer drop down store selector to default to "Create New", unless the user has defined a default data store for the workspace.

### Proposed By

Morgan Thompson

### Assigned to Release

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

Currently the catalog sets the default store to be the first store (alphabetically) in the workspace. There is no way to set the default store manually and if the Workspace is not empty the Importer screen will default to the first available store. It is desired that the store selector defaults to "Create New" to reduce user confusion when importing. 

## Proposal

Make the default choice of the store selector in Importer be "Create New". Followed by an update to the UI to add a checkbox to set the default store in a workspace. Checkboxes will need to be added to the store edit, Importer, and create new store pages. Additionally a "default" column will be added to the store view table (ie. as in the workspace view table), the store view will have to be sorted by workspace name to make it readable.

### Feedback

### Backwards Compatibility

## Voting

Project Steering Committee:

* Alessio Fabiani
* Andrea Aime
* Ben Caradoc-Davies
* Christian Mueller
* Jody Garnett
* Jukka Rahkonen
* Phil Scadden
* Simone Giannecchini

Committers:

* 

## Links

* [GEOS-5000](https://osgeo-org.atlassian.net/browse/GEOS-5000)