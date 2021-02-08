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



## Objectives ##

(1.) As it was already mentioned before, the main objective of
this format is to enable transfer of the triangulated geometry
including important geometry features, like nodes, edges,
faces or groups of those, from one software to another.

(2.) Implementation of readers and writers should be as simple
as possible. When compromise needs to be done, then simplicity
of implementation if a reader is more important, then of writer.
Ultimately it should be possible for the programmer, who never
saw this format before, to implement reader in several hours.
This should facilitate adoption of this format in both:
official public software solutions and in inhouse one-shot
ad-hoc solutions.

(3.) The format should be more or less efficient (it
should try to avoid redundancy, which one can see e.g. in
STL format). But of course, if performance is really an issue,
then binary version of this format should be used.

(4.) The format will try follow the principles used by many
software packages: first nodes are defined, then elements
definition refer these nodes. Then other definitions refer
to nodes and elements. On the other hand it is clear, that
different packages differ in details (sometimes significantly),
so it is simply impossible to match everyone.

(5.) It is desireable, that text and binary versions of format
are as close as possible (as long as it does not contradict
major objectives).

(6.) It is desireable, that this format is as close as possible
to more complicated formats e.g. to Linear Mesh. In best
case it should be absolute subset of Linear Mesh Format.


## Required features ##

(#) Representation of triangulated geometry. We will go with
the approach, where first the coordiates of nodes are defined
and then elements (in our case triangles) are built by
referencing the nodes.

(#) To simplify reading we will require asserting number of
elements for each list in the file (e.g. nodes and elements).

(#) File should assert version of the format it uses. But to
keep things simple I don't want to put it into the file content.
Instead I suggest to put it into the file extension. This will
require though, that the version is single simple number.
But I think, it should not be a problem, because I don't expect,
that many versions of the standard will be needed.

(?) Theoretically requiring, that all fields are fixed width
may simplify reading. Should we require it?


----------

[Home](Home)