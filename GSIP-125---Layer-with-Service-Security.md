GSIP 125 - Layer with Service Security
======================================

Overview
--------
Extend layer security to be service/operation specific.

#### Proposed By

Niels Charlier

#### Assigned to Release

Unknown

#### State

**Under Discussion**, In Progress, Completed, Rejected, Deferred

Motivation
----------
At the moment the GeoServer integrated security subsystem supports both service security and per layer security, but it does not support combining the two. For example, it is not possible to specify access to a specific OWS service only for one specific layer. It is currently possible to accomplish this using a third party security subsystem. However, some users may wish to continue to use the integrated security and still have some basic support for this possibility.

Proposal
--------
The proposal is to extend the **layer security** system and leave the existing service security untouched.

Access permissions to layers is currently configurable by entries in the
GEOSERVER*DATA*DIR/security/layers.properties property file, using
the following syntax:

    namespace.layer.accessmode=ROLE_1[,ROLE_2][, ...]] 

Where accessmode is 'r' (read), 'w' (write) or 'a' (admin).

I propose the possibility to add an alternative type of rule to the same file, that uses the following syntax:
   
    namespace.layer.s.service.operation=ROLE_1[,ROLE_2][, ...]] 

Note that 's' is a fixed symbol referring to a service rule. Service and operation may be replaced by a '*' character to specify the global level (all operations / all services), the most specific rule present is always selected. 

In the absence of a service rule for a specific layer (or workspace), a more global service rule is applied. In the absence of a global service rule, access to everyone is assumed (this consistent with the existing access rules). 

Note that service security specified in the GEOSERVER*DATA*DIR/security/services.properties file are applied before layer security and therefore which is the most restrictive of services.properties and layers.properties will decide.


Proposal, Overlapping rules (discussion)
-----------------------------------------
's' and 'r'/'w' rules for the same layer overlap with each other. There is no interference between 's' rules and admin access per se, except that 'a' implicitly allows 'r' and 'w'.

I see three possible solutions to this problem: 

* The most restrictive approach. This means in practice that if a user has access to a service overlapping 'r' and 'w' rules still apply for this service (which may still prevent him/her to use the service); but if a service rule does not allow this user access he/she cannot either read or write through this service.

* The least restrictive approach. This means in practice that if a user has access to a service overlapping 'r' and 'w' do not apply for this service, he/she can both read and write through this service; but if a service rule does not allow this user access, existing 'r' and 'w' rules may still override that.

* Service rules cancel out all access mode rules. This means in practice that if a user has access to a service he/she can both read and write through this service irrespective of any r/w rules; and if a service rule does not allow this user access he/she cannot either read or write through this service irrespective of any r/w rules.

The benefit of the second option is that it is in line with the relationship between 'a' and 'r'/'w' in which the least restrictive rule is also chosen. In fact, if we do not take this option the relationship between 'a', 'r'/'w' and 's' becomes rather complicated. For example: we wish to use a service to read a layer. 'a' overrides 'r' in allowing the access, but 's' overrides 'a' in not allowing the service.

Proposal, Implementation
------------------------
Apart from the current DataAccessRule class (which will remain to operate as previously), there will be a new class ServiceDataAccessRule with a common parent AbstractDataAccessRule. The parser is updated to produce both kinds of data access rules.

The security check is done through the ResourceAccessManager.
Before applying Layer Security to the SecuredCatalog, the requested service and operation are retrieved and specific action is taken based on this information.

Feedback
--------

This section should contain feedback provided by PSC members who may
have a problem with the proposal.


Backwards Compatability
-----------------------
There is full backwards compatibility. All existing rules still work. Service security still works.


Voting
------


Project Steering Committee:

    Alessio Fabiani
    Andrea Aime
    Ben Caradoc-Davies
    Christian Mueller
    Gabriel Roldán
    Jody Garnett
    Jukka Rahkonen
    Justin Deoliveira
    Phil Scadden
    Simone Giannecchini
