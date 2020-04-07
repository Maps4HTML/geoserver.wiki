# GSIP 190- Basic Authentication with external HTTP Authentication service

## Overview
A new Authentication Provider that can be used to authenticate user/credentials through an external web service.

### Proposed By

Imran Rajjad
Nuno Oliveira 

### Assigned to Release

This proposal is for GeoServer 2.18-RC, 2.17.1 and 2.16.4

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

GeoServer already provides various [Authentication Providers](https://docs.geoserver.org/stable/en/user/security/auth/providers.html) (e.g LDAP and JDBC). In addition there is also the [Key authentication module](https://docs.geoserver.org/stable/en/user/community/authkey/index.html#key-provider-using-an-external-web-service). Taking motivation from these existing modules, a new authentication provider is proposed through which user credentials can be authenticated through an external web service. This is similar to the JDBC and LDAP providers with the difference of credentials being sent to a web service.

## Proposal

### High Level Plan

![](https://docs.google.com/drawings/d/e/2PACX-1vSK6UgSjPuoTLMraMnh6IRWiebePE6YPejREpiN8iNSu_qFRNQ4cQ0ZvjcXDLE9Wk1G0Rr80idClnsd/pub?w=960&amp;h=720)

### Backwards Compatibility

This is an add-on capability and has no backward compatibility issues.

## Feedback

## Voting

Project Steering Committee:

* Alessio Fabiani: 
* Andrea Aime: 
* Brad Hards: 
* Ian Turton: 
* Jody Garnett: 
* Jukka Rahkonen: 
* Kevin Smith: 
* Simone Giannecchini:  

## Links

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-1234-discussion-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2014-04-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2016-05-12-tt5142734.html)