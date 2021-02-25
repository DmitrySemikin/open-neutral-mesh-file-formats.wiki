[Home](Home)

----------

# Neutral Triangular Mesh (Text) - Reasoning #

[Neutral Triangular Mesh (Text) v1 - Draft](neutral-triangular-mesh-text-v1)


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
of implementation of a reader is more important, then of writer.
Ultimately it should be possible for a programmer, who never
saw this format before, to implement reader in several hours.
This should facilitate adoption of this format in both:
official public software solutions and in inhouse one-shot
ad-hoc solutions.

(3.) The format should be more or less efficient (it
should try to avoid redundancy, which one can see e.g. in
STL format). But of course, if performance is really an issue,
then binary version of this format should be used.

(4.) The format will try to follow the principles used by many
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



## Discussion of particular features ##

### File Encoding ###

Originally I thought, that we should not need anycharacters
except those needed to represent numbers. But then I realized,
that to efficiently transfer element groups it would be very
beneficial to be able to give a name to the groups (which can
then be set to name of corresponding boundary condition etc.).

So, probably having textual fields in the file may be
acceptable. But we still should not forget, that simplicity
of implementation of Reader is our main goal, so it will be
required, that file uses only 1-byte characters and in
particular only ASCII characters (further restrictions may
be defined, for particular fields, which accept textual
values).


### Comments ###

Parsing of comments makes writing of reader more complicated
and calculation of offsets of beginnings of particular sections
of the file virtually impossible.

For this reason this file format does not support comments.


### Numbering of entities ###

Having entity numbers explicitly in the file may offer
certain advantages, among others:

* Easier to read for human.
* There is no question, if enumeration starts with 0 or 1.
* It supports sparse enumeration, which is naturally
  internally used by many systems (more or less logical
  consequence from ability to delete entities).

But exactly the latest point makes this feature not desirable
for this format. Support of spart enumeration makes writing
of reader more complicated.

Giving up on using explicit entity numbers will make
implementation of writers more complicated in certain
situations, but as described in Objectives, simplicity
of writing readers has priority.

Conclusion: File format should not use explicit numeraiton
of entities. Instead entities should be numerated according
to their order.

Possible exception is Groups of Elements, because those
will most likely be identified not only by numerical ID,
but also by textual name. Besides it is not expected, that
the files will contain huge amount of groups (compared to
nodes and elements), so use of maps is not expected to have
significant performance implications.


### Supported element types

Initially my idea was, that this simpliest format should support
only triangular elements. But then I realized, that it is not
enough to fulfil all the objectives. Indeed, we want to be
able to store information about important geometry features.
But those features are not neccesserily defined by faces, but
they may also be defined by edges or nodes. To be able to store
this information in the file we need to be able to denote
elements of these types in the mesh. As such, we have to support
not only triangles as the elements, but also nodes and edges.
So, the following element types will be supported by the file
format:

* nodes (defined by single node)
* edges (defined by two nodes)
* triangles (defined by three nodes)


### Grouping of elements of different types ###

As it was discussed in another section we need to support
multiple element types. This can be done in two ways:

* Either one can mix all elements independently from its
  type and for each element specify its type (either before
  the list of nodes or in separate array).
* Or elements of each type may be grouped together so that
  each group contains only elements of one type.

I believe, that from the point of view of simplicity of
reader implementation it is favorable to use second approach.
Firstly, if internal representation of the system, which
reads the file uses separate storage for elements of each
type, then it does not need to sort the lements while
reading.

Besides, if all the records in the list of elements have the
same format, then it is easier to skip the section if it is
needed.

This approach introduces one question though: how to enumerate
the elements: should the numbering be independent in each
group or should it go through all the groups? This is
important to be able to define groups of elements, which of
course should be heterogeneous.

I think, that numbering in each group should be independent.
Than to reference some element one would need to provide not
only its ID, but also its type. If some system would use
such an approach for internal representation, then probably
having auxiliary table of all elements with single numeration
would provide some benefits, but for the needs of file format
it does not seem to be neccessary.


### Arbitrary width (separator driven) vs fixed width ###

TODO

### Sections ###

TODO

----------

[Home](Home)