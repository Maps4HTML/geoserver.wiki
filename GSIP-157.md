# GSIP 157 - Track modified properties in CatalogPostModifyEvent

## Overview

Proposal to update the CatalogPostModifyEvent (and associated firePostModifed methods) to track changed values, similar to the current implementation of CatalogModifyEvent.

### Proposed By

Torben Barsballe

### Assigned to Release

This proposal is for GeoServer 2.11-beta.

Update: This proposal missed the window for 2.11-beta. Marking as deferred, to be addressed after the code-freeze.

### State

* [ ] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [x] Deferred

### Motivation

It would be very useful to have access to the list of values that changed during a Catalog operation in the CatalogPostModifyEvent. This proposal would also bring the CatalogPostModifyEvent up to feature-parity with the CatalogModifyEvent.

## Proposal

The CatalogModifyEvent tracks the following information:

* The CatalogInfo object being changed, before the change is applied
* A list of properties that will be changed, along with there pre-change and post-change values.

The CatalogPostModifyEvent only tracks the CatalogInfo object after the change has been applied.

There are cases where it would be very useful to have access to the list of changed values in the CatalogPostModifyEvent. To this end, I propose updating the CatalogPostModifyEvent to track this changed values, in the same way as the CatalogModifyEvent.

## Backwards Compatibility

This change is not Backwards Compatible, as it involves the following API Changes:

* Public methods `getPropertyNames`,`getOldValues`,`getNewValues` added to **CatalogPostModifyEvent** interface.
* Public methods `getPropertyNames`, `setPropertyNames`, `getNewValues`, `setNewValues`, `getOldValues`, `setOldValues` added to **CatalogPostModifyEventImpl**.
* The arguments `List<String> propertyNames`, `List oldValues`, `List newValues` have been added to the package private method `firePostModified` of **AbstractCatalogDecorator**, **AbstractFilteredCatalog**, **CatalogImpl**, and **SecureCatalogImpl**, and to the protected methods `beforeSaved` and `afterSaved` of **AbstractCatalogFacade**.

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani:
* Andrea Aime:
* Ben Caradoc-Davies:
* Brad Hards: 
* Christian Mueller: 
* Ian Turton: 
* Jody Garnett: +1
* Jukka Rahkonen:
* Kevin Smith:
* Simone Giannecchini:

## Links

* Email Discussion
  * [Discussion CatalogPostModifyEvent functionality](https://sourceforge.net/p/geoserver/mailman/message/35655975/)
* Initial Pull Request - https://github.com/geoserver/geoserver/pull/2101
* Jira issue: [GEOS-7987](https://osgeo-org.atlassian.net/browse/GEOS-7987)