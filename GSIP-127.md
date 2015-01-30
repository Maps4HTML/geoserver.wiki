GSIP 127 - Name Validation / Migration
======================================

Overview
--------

Propose the creation of a Naming class to capture the naming restrictions our different protocols operate under. This utility class can be used to translate from our internal "catalog names" into a string suitable for use with each protocol.

#### Proposed By

Jody

#### Assigned to Release

This proposal is for GeoServer 2.7.x and back ported to 2.6.x as a bug fix.

#### State

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected

Deferred

Motivation
----------

This proposal comes out of issues reported again 2.7-beta:

* Users have created "styles" that do not match our filename restrictions
* WCS coverages are commonly start with a number, this is different from WFS where featureTypes are restricted to be XML safe
* The REST API and User Interface do not consistently validate names when creating and editing
* Updating: When introducing a new naming restriction GeoServer should be in position to migrate configuration (or at least provide warnings) 
* Clients written against the previous naming restrictions should continue to function (although perhaps with warnings)

Proposal
--------

Introduction of a Naming utility class:

```
enum NameValidation {
   STYLE, WORKSPACE, WMS_LAYER, WCS_COVERAGE, WFS_FEATURE_TYPE;
   
   /**
    * Recommended name, safe for use in the provided context.
    * Used to generate a default name.
    */
   Name recommended( String nativeName );

   /**
    * List of warnings, if any, for using the provided name.
    */
   List<String> validate( String name );

   /**
    * Used during catalog load to migrate invalid names.
    * Can be used as a fallback for catalog lookup to ease client migration.
    */
   Name migrate( String name );
}
```

* NameContext.STYLE.migrate( "foo::bar" ) returns "foo__bar":
 
  * During catalog load this is used to fix up filenames and style references as required (introducing a number to prevent a name collision as needed).

  * REST API clients would be expected to use the now fixed name
  
  * WMS clients requesting the style "foo::bar" will receive a warning (the name is not valid), a catalog lookup will be attempted with the migrated name. This will ease client migration (while introducing the possibility of the wrong style being retrieved).

  * What about confusion between workspace style and a style with ":" in it? The one report we have of this issue used "::" to seperate out "tags" for a style. The use of the migrate method above should allow them to recover. We may need to, as a temporary measure, introduce additional catalog lookups controlled by a -D flag.

* NameValidation.STYLE.validate( "$$$" ) returns "Invalid name for WMS style".

* NameValidation.STYLE.recommended( "foo" ) used when generating an initial style name (from GUI or importer).

* NameValidation.WORKSPACE.validate("The Past Through Tomorrow") returns ("Workspace names are limited to 15 characters", "Workspace names may not contain whitespace").

* NameValidation.WFS.recommend( "13A" ) generates "_13A" for use as a default FeatureType name when publishing a shapefile "13A.shp".

* NameValidation.WFS.validate( "13A" ) generates ("Invalid name for use with XML formats").
 
* NameValidation.WCS.validate( "13A" ) generates an empty list (as the name is valid).

The bulk of the work will be introducing the use of this class where names are used.

* REST API
* OGC Services: WMS, WFS, WCS
* UI Forms
* Catalog Migration

Feedback
--------

Initial feedback indicates that this issue is not isolated to workspace styles.

Jukka has noticed a number of issues around naming limitations in the REST API.

David Winslow disliked the complexity of search the catalog with a range of "fixed names". I have attempted to simplify above.

Backwards Compatibility
-----------------------

This fix does not effect backwards compatibility (although the configuration on disk will change the resulting catalog data structures are not modified).

This fix will introduce warnings for existing clients that have hard coded invalid style names (example "foo::bar").

When names are migrated proper event notification will need to be sent out so GWC can destroy the prior cache (recorded on disk using a hash of layer, style and rendering parameters).

Voting
------

Project Steering Committee:

* Alessio Fabiani
* Andrea Aime 
* Ben Caradoc-Davies
* Christian Mueller
* Gabriel Roldán
* Jody Garnett
* Jukka Rahkonen
* Justin Deoliveira
* Phil Scadden
* Simone Giannecchini

Committers:

* 

Links
-----

* [Email Discussion](http://osgeo-org.1560.x6.nabble.com/Regression-in-2-7-x-valid-coverage-names-are-rejected-because-not-valid-xml-names-tt5183102.html)
* http://jira.codehaus.org/browse/GEOS-6811

Related tickets:
http://jira.codehaus.org/browse/GEOS-3132

http://jira.codehaus.org/browse/GEOS-3243

http://jira.codehaus.org/browse/GEOS-3267

http://jira.codehaus.org/browse/GEOS-3351

http://jira.codehaus.org/browse/GEOS-3442

http://jira.codehaus.org/browse/GEOS-3443

http://jira.codehaus.org/browse/GEOS-3918

http://jira.codehaus.org/browse/GEOS-3948

http://jira.codehaus.org/browse/GEOS-4339

http://jira.codehaus.org/browse/GEOS-4348

http://jira.codehaus.org/browse/GEOS-4626

http://jira.codehaus.org/browse/GEOS-4754

http://jira.codehaus.org/browse/GEOS-5057

http://jira.codehaus.org/browse/GEOS-5058

http://jira.codehaus.org/browse/GEOS-5108

http://jira.codehaus.org/browse/GEOS-5192

http://jira.codehaus.org/browse/GEOS-5323

http://jira.codehaus.org/browse/GEOS-5356

http://jira.codehaus.org/browse/GEOS-5605

http://jira.codehaus.org/browse/GEOS-5873

http://jira.codehaus.org/browse/GEOS-5950

http://jira.codehaus.org/browse/GEOS-6073

http://jira.codehaus.org/browse/GEOS-6108

http://jira.codehaus.org/browse/GEOS-6255

http://jira.codehaus.org/browse/GEOS-6571

http://jira.codehaus.org/browse/GEOS-6606

http://jira.codehaus.org/browse/GEOS-6722

http://jira.codehaus.org/browse/GEOS-6740

http://jira.codehaus.org/browse/GEOS-6811
