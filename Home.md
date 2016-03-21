GeoServer maintains a small GitHub wiki to document our change control process. Our previous [Confluence Wiki](http://rancor.boundlessgeo.com:8080/display/GEOS/Welcome) remains available for a limited time.

Contents:

* [[Proposals]]
* [[CITE Sprint]]
* [[GSOC Ideas]]
* [[Maintenance]]

## Wiki Tips and Instructions

To edit wiki content sign up with GitHub and use the *Edit* and *New Page* buttons at the top of each screen. This will create a fork of the wiki, which is then used to submit a pull request.

For more information:

* https://help.github.com/articles/markdown-basics
* http://github.github.com/github-flavored-markdown/

GitHub wikis are a normal git repository where GitHub draws each page of content. If you wish to clone the repository there is a *Clone this wiki locally* button in the right sidebar.

## Proposals

Change control for the project is managed using quick proposals which are reviewed, discussed and approved by the Project Steering Committee. For more information check out our developers guide page on [GeoServer Improvement Proposals](http://docs.geoserver.org/latest/en/developer/policies/gsip.html).

Add a link to the [[Proposals]] page design and discussion section:

```Markdown
Design and Discussion
=====================

The following proposals are currently being set up and/or voted on.

* [GSIP 1234 - Title](GSIP-1234)
```


Please name your page with a short GSIP-1234 name so the page is easy to reference in email.  When creating the page the following [template](GSIP-XXXX) can be cut and pasted when creating a new proposal:

```Markdown
# GSIP 1234 - Title

## Overview

### Proposed By

John Doe

### Assigned to Release

This proposal is for GeoServer 2.6-beta.

### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

## Proposal

### Backwards Compatibility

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

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/GSIP-113-ResourceAccessManager-to-Build-Security-Filter-tt5135281.html)
* [Pull Request 123](https://github.com/geoserver/geoserver/pull/123)
* [GeoTools / GeoServer Meeting 2014-04-01 ](http://osgeo-org.1560.x6.nabble.com/GeoTools-GeoServer-Meeting-2014-05-27-tt5142734.html)
```