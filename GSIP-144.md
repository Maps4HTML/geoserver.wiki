# GSIP 144 - LDAP UserGroupService

## Overview

### Proposed By

Niels Charlier

### Assigned to Release

This proposal is for GeoServer 2.11 and later.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

There is no LDAP UserGroupService yet. Some people might want one. For example, to use the integrated geofence with ldap, because the integrated geofence relies on a UserGroupService.

It would be implemented in an analogue way to the RoleService: executing LDAP queries from the different method implementation to retrieve the requested user information. Configuration would also be similar to the RoleService and AuthenticationService.

## Proposal

Introduce an LDAP implementation of the UserGroupService interface.

### Backwards Compatibility

No issues.

## Discussion



## Voting

Project Steering Committee:

* Alessio Fabiani: 
* Andrea Aime: 
* Ben Caradoc-Davies: 
* Brad Hards: 
* Christian Mueller: +1
* Ian Turton: 
* Jody Garnett: 
* Jukka Rahkonen: 
* Kevin Smith: 
* Simone Giannecchini:  +1

## Links

* [Email discussion](URL_OF_EMAIL_DISCUSSION_THREAD_EG_NABBLE)
* [Pull request PULL_REQUEST_NUMBER](https://github.com/geoserver/geoserver/pull/PULL_REQUEST_NUMBER)
* [GeoTools / GeoServer Meeting MEETING_DATE ](URL_OF_MEETING_NOTES_EMAIL_EG_NABBLE)