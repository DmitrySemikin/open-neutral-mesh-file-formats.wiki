[Home](Home)

----------

# Neutral Triangular Mesh (Text) - Reasoning #

[Neutral Triangular Mesh (Text) v1 - Draft](neutral-triangilar-mesh-text-v1)


## Purpose of this file format ##

Purpose of this format is to provide a way to transfer
triangulated geometry from either CAD or other pre-processing
software to another package, which is capable of surface
re-meshing and/or volume meshing and probably further
pre-processing functions.

The format, which is currently used to achieve this goal
is STL, because virtually every CAD and simulation software
supports reading and writing this format. But STL lacks
several important features, which makes its use in this
context quite inconvenient. On a first place it is inability
to designate groups of facets, which would represent faces
(or other regions) of the geometry to enable transfer of
boundary conditions, important geometry features, which
should be respected during meshing etc. Overcoming of these
shortcomings, while keeping the format as simole as possible
(to simplify implementation of readers and writers) is one
of the main objectives of this format.

Also this format can be used for another purposes,
e.g. to transfer prepared triangulation for the problems,
which require triangular meshes.


----------

[Home](Home)