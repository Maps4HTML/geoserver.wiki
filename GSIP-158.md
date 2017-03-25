# GSIP 158 - NetCDF Output Support for Variable Attributes and Extra Variables

## Overview

### Proposed By

Ben Caradoc-Davies

### Assigned to Release

This proposal is for GeoServer 2.12-beta.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

NetCDF/GRIB sources contain rich metadata in the form of variable attributes and extra variables that give meaning to data. When a coverage is read from a NetCDF/GRIB source, this information is lost, even if the output from GeoServer is NetCDF that is capable of representing this information.

## Proposal

### User interface changes

[[gsip-158-netcdf-output-settings-current.png]]

[[gsip-158-netcdf-output-settings-proposed.png]]

### Implementation

* Addition of coverage property `SourceUrl`
* Implementation of the new behaviour in `NetCDFOutputManager`


### Backwards Compatibility

The proposed implementation is designed to preserve existing functionality and behaviour. Configuration files that lack the new setting will continue to work as before.

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani: 
* Andrea Aime: 
* Ben Caradoc-Davies: 
* Brad Hards: 
* Christian Mueller: 
* Ian Turton: 
* Jody Garnett: 
* Jukka Rahkonen: 
* Kevin Smith: 
* Simone Giannecchini: 

## Links
