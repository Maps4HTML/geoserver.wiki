GSIP being worked on

GSIP ### Extend Layer Groups apply scale ranges to descendants
==============================================================

Overview
--------

Extend the LayerGroupInfo interface and its implementations to store a range of scales for each layer the same way as is done for style.

#### Proposed By

Kevin Smith

#### Assigned to Release

The release that this proposal will be implemented for is 2.8.

#### State

Choose one of:

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

Motivation
----------

The present way to control the visibility of a layer in a scale dependant way is to apply min and max scale denominator attributes to the rules within a style applied to it.

When constructing a complex layer group, the scale ranges of the sublayers will be interdependant in a way that makes more sense to keep track of at the layer group level (the upper bound of one is likely to be the lower bound of another).  This would also reduce the need for the creation and maintenance of multiple styles that exist only to apply different scale ranges while otherwise being identical.  A layer used several times with the same style in different layer groups could have different ranges to suite each group.

Proposal
--------

### API Change

Prior to this proposal `LayerGroupInfo` declares the following methods:

    List<PublishedInfo> getLayers();
    List<StyleInfo> getStyles();
    List<LayerInfo> layers();
    List<StyleInfo> styles();

The `get` variants return the internal lists of layers and styles for those layers in a 1-1 correspondance.

The methods without the `get` prefix return lists that have been filtered and which have flattened any descendant layer groups.

This proposal would add 

A new class `ScaleRange` with attributes `maxDenominator` and `minDenominator` with the same semantics as they have on the a GeoTools style `Rule`.  It would also provide methods for intersecting scale ranges and possibly for applying itself to a `Rule`.

`LayerGroup` and its implementations would then be extended with two new methods.

    List<ScaleRange> getScales();
    List<ScaleRange> scales();

With the same 1-1 mapping to layers that styles have.

#### Implementation

The `LayerGroupHelper` support class would be extended to do the processing, including intersecting scale ranges of descendant layer groups.

When the WMS module requests the StyleInfo objects and loads the style data structures it would run a visitor over the style to apply the scale ranges (intersecting them with any that may already be present).

#### Notes

* ScaleRange might make more sense being put up stream in the GeoTools styling module as an aid in doing similar manipulations of scale visibility.
* A more drastic change would be to replace the parallel lists with a single list of objects that reference the child, style, and scale range.  This would make other such extensions easier and could reduce the amount of logic being duplicated in `LayerGroupHelper` but would have more significant issues for backward compatibility.

Feedback
--------

This section should contain feedback provided by PSC members who may
have a problem with the proposal.

Backwards Compatibility
-----------------------

The default scale range  if none are specified would be universal, which would replicate the current behaviour.

Voting
------

* Alessio Fabiani: 
* Andrea Aime: 
* Ben Caradoc Davies:
* Christian Mueller:
* Gabriel Roldan:
* Jody Garnett:
* Jukka Rahkonen:
* Justin Deoliveira:
* Phil Scadden: 
* Simone Giannecchini:

Links
-----

-   [[GEOS-7063](https://osgeo-org.atlassian.net/browse/GEOS-7063)]
    Easier way to control scale based visibility of layers
-   [[Email
    Discussion](http://osgeo-org.1560.x6.nabble.com/Specifying-scale-ranges-for-layers-in-layer-groups-GEOS-7063-td5210695.html)]
