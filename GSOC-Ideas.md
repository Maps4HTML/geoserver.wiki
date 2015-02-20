Welcome to the GeoServer landing page for Google Summer of Code students. This page collects a couple ideas to get you thinking - but we really want to encourage creativity.

The GeoServer project is Java based, making extensive use of Maven for its build system. Students are expected to be comfortable forking GeoServer and following the developers guide build instructions. If you have any difficulty with this step please ask on the geotools-developer list.

Past experience has shown that communication is a key success factor for GSOC participation. Successful applicants will have demonstrated the ability to communicate in public by introducing themselves on the mailing list. You can use this as an opportunity to ask questions or collect feedback on your proposal.

## 2015 GeoServer Ideas

### GeoServer User Interface Upgrade

GeoServer uses an earlier version of the wicket library and we would like assistance updating.

The user interface has also grown organically over time - here are some ideas for improvement:

* adjust page and tab layout for wide screen monitors
* review configuration options and gather under appropriate headings

### CITE Certification Tests

GeoServer uses these CITE Team engine for external black box testing. The CITE Team engine project is open source (and is based on XML technologies). There is an opportunity to update GeoServer to use the latest CITE Team Engine (provided by the OGC industry standards group).

Previous experience has shown this work requires a balance of technical and communication skills. The opportunity to collaborate with the OGC should provide a range of industry connections.

## 2015 GeoTools Ideas

### Vector Math Performance

Here is an interesting project (requiring working with the GeoTools and GeoServer codebase). The map making requires a lot of use of matrix algebra - we have traditionally used the *vecmath* project provided as part of Java 3D. 

The license for this library requires it be distributed as part of Java 3D (and not on its own) so we should make make plans to find a replacement. The good news is there are lots of options (that perform better).

Research indicates the following methods are used:

- GMatrix.invert() - called by AdvancedAffineBuilder, BursaWolfTransformBuilderm ProjectiveTransformBuilder
- GMatrix.mul(GMatrix) called by BursaWolfTransformBuilder, GeneralMatrix
- GMatrix.mul(GMatrix,GMatrix) called by AdvancedAffineBuilder, BursaWolfTransformBuilder, ProjectiveTransformBuilder, ConcatenatedTransform
- GMatrix.negate() called by AdvancedAffineBuilder, BursaWolfTransformBuilder
- GMatrix.sub(GMatrix) called by MathTransformBuilderTest
- GMatrix.sub(GMatrix,GMatrix) called by AdvancedAffineBuilder, BursaWolfTransformBuilder
- GMatrix.transform() called by AdvancedAffineBuilder, BursaWolfTransformBuilder, ProjectiveTransformBuilder 

While this does not represent heavy matrix use, the resulting code is performance critical.

Initial discussion indicates that https://code.google.com/p/efficient-java-matrix-library/ is recommended.