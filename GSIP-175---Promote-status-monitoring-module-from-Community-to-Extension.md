# GSIP 175 - Promote status monitoring module from Community to Extension

## Overview

Proposal to promote the community `status-monitoring` module to an extension:
* [Documentation](https://docs.geoserver.org/latest/en/user/community/status-monitoring/index.html)
* [Source code](https://github.com/geoserver/geoserver/tree/master/src/community/status-monitoring)

![Status Monitoring](https://docs.geoserver.org/latest/en/user/_images/gui.png)

### Proposed By

Nuno Oliveira

### Assigned to Release

This proposal is for GeoServer 2.16-RC

### State

* [x] Setup
* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

### Motivation

The ``status-monitoring`` community module provides a straightforward access to the server \ VM resources status where GeoServer is running. This is very useful for small or medium installations, which are quite common, that don't have a full featured monitoring system configured. This module also removes the need of having SSH (or other) access to the server \ VM to check the most common resources status (RAM, disk, CPU, etc ...).

This module has been around for a fair amount of time (contributed September 2017), and has been successfully running in several production environments. Library OSHI is used to retrieving system-level information without depending on native libraries or DLLs, relying solely on Apache JNA. Major operating systems (Linux, Windows and MacOX) are supported out of the box. If a specific sensor is no available it will be ignored and listed has ``NOT AVAILABLE``.

## Proposal

To move the community `status-monitoring` module to extension status. The `status-monitoring` module has been a community module for a long time (contributed September 2017), and has been successfully running in several production environments since then.

No other community module or extension offers similar fucntionality.  

At this point, the module already satisfy many of the requirements for promotion:

- [x] The module have at least a "handful" of users: it is installed and running in several production environments, although I cannot produce an evidence of that, apart from the fact that we are investing in promoting it to an official extension and step forward has its maintainer.
- [x] The module have a designated and active maintainer: Nuno Oliveira will be the official maintainer.
- [ ] The module is considered "stable" by the majority of the PSC.
- [x] The module maintains 40% test coverage: The package scores a 96% line coverage with Jacoco.

![JaCoCo Coverage](https://lh3.googleusercontent.com/rFia1gJgI6kJGDKYslBCMEE3EczcAupOIuD7ILMtqg7hthGZgNA4uHJ1bF45XPlnpoMDSGkdPPESoE9SoC1YhFpkGHRFJuwb2H7cUCrEij0S2xh7qIc1KZt3zxdMnG7JWaCbfhNaL671nuEU3mpCbRpX-NUlJK3Y43p_Nc-lfdKnzNnoQUBP89COCFEGNxjtXHNTRR7y9RQ5l3EGqJ77izejvBrMl7qeWiRby6KTC6Bco3PNbs_7cLZS9VITeErc_HPFnXN2NaYj7CjgS1yThnF-fY_lC-uDIxyO9m3BZokOmpHHnmUpR64L0AfMVx_2CN0o8CpyDcDtkMscFu51ahM8AO2A34iwgeAe0c8PSKpCWJGV7M4slLCrUsgOwvn1yBVJdNcsQRDna4D2Z_VbVn1xu7fR5uCgP0B9fcoe031QcC_s7QEG44_ZJZFYhXc_OTkUDKtN9bzjkmjMUBABm-lW5gWJYe1dYpHA7usXmphYee0BRHOxQNdc04mPHkqJsXoNzYjuabMvJL5BrgkFlZITAZFBmnmfE3Ndm2cN9Wr6z3fYTPmGmymu-VoRzxcb3WcbQVD09OzZJFxkaBDzZBk0mBm6kfWORumVnDhrBu6vu5qavpXswbFZK03Wwsct4thR7JhttbUXnxk_vrt8jszmksVKzlg=w1188-h179-no)

- [x] The module has no IP violations.
- [x] The module has a page in the user manual, [Status Monitoring](https://docs.geoserver.org/latest/en/user/community/status-monitoring/index.html)
- [x] The maintainer (Nuno Oliveira) has signed the GeoServer Contributor Agreement.


## Backwards Compatibility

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

* Email Discussion - WIP
* Pull Request - WIP
* Jira issue - WIP
