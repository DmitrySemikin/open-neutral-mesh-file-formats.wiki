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

When storing sequences of the numbers in a file one needs to
decide, how to identify position of the numbers within the
line.

One approach is to use fixed width fields to store numbers.
When this approach is used, then there is no need to
introduce separators between the numbers. The benefit of this
approach is that it is easy to read numbers from it:
one just needs to read given number of bytes, then probably
trim whitespaces, if they are allowed and then convert them
to number. Another benefit is that it is possible to calculate
location of any field or of the end of the list. There are
still disadvantages: first, if the number is allowed to
span across all the characters reserved for the field,
then it may be not easy to read the file for human,
as all the numbers may join to single line. Another disadvantage
is that this format usually requires more space, then
then one with separators. Finally big disadvantage of this
format (IMO) is that one has to either specify precision
of all fields in advance without giving any pssibility
to imporove it in the future, if the precision needs to
be higher, or if space needs to be saved. Alternatively one
may add precision as a field of the file format somewhere
in the file header. But this makes reading of such format
more complicated.

Another approach is to use some separator (e.g. whitespace or tab
or comma). In this case one needs to read number until next
separator is found. Usually this format is more readable and
quires less space, then fixed width format. And probably most
importantly, writer may freely decide, which precision to
use for numbers and reader will naturally catch up by just
reading till the next separator. The drawback
is that one cannot calculate the offset of the particular field
or of the end of the array. Sometimes to improve the readability
the numbers re alligned. In this case the benefit related to
the saved space becomes less prominent.

We want to simplify the job of developers of file Reader. To
acheive this we will use combined approach. All fields will be
fixed width, but additionally one whitespace will be added at
the beginning of each field. For the fields 2, 3, etc... it will
serve as a separator and for the first field we will add it to
unify format of the field and make it independent from its position
in the line.

There are three kinds of fields used in this file format. And they
should have the following lengthes (for all the fields of this type
within the file):

* Integers. Used as group type id (file section id), and node ides.
  I don't expect any of this numbers to exceed 1e12 in near future,
  so all integers should have 12 digits (and one whitespce in front
  of it).
* Floating points. We want to support full precision of 64-bit
  floating point numbers. It is "1." + 15 digits after the dot +
  "e+" + 3 digits of exponent, which is 22 digits (or more precisely
  22 places) in total, + 1 whitespace in front of the digit.
* Text fields. All text fields should be 100 characters + 1 character
  in front of the field.

To improve readability of the file by a human it is not mandated to
fill all the places with digits. It is also OK to pad the digits
with whitespaces, which is especially relevant for integers to
avoid padding with zeros on the left. For simplicity of reading by
buth: humans and computers, then numbers should be right aligned
(i.e. if padding with whitespaces is used it should be on the left
from the number).

One can argue, that having such a large field sizes for all numbers
is a waste of space. But e.g. for floating point numbers, which are
used only for the definition of nodes simple estimation gives:
One node is defined by 3 numbers. Each needs 23 bytes + 1 byte for
EOL. This is 70 bytes per one node. Reasonable size of the model,
which I was working with is about 1e8 elements and it usually
has significantly fewer nodes. But even for 1e8 nodes one would
need 70 * 1e8 Bytes, which is ~ 7GB (it is only for nodes, of 
course), which sounds like a reasonable
number for me for such a big model. Besides, file written in this
format will allow to ZIP it quite efficiently. And if the performance
and space efficiency is really a problem (which is usually the case
for these big models, one needs to switch to binary variant of this
format).

Notice: There is still an option to introduce in the header of the
file an option (or several options), which would specify the precision
used in this file. IMO this will unnecceserily complicate reading
of the file, so I would probably give up this option for now.

Notice: Declared precision of numbers in the file dictates, that
readers must use at least 64 bit integers and at least 64 bit
floating point numbers to read files of this format.

TODO: In fact most of the models used on normal workstations
may be covered by 32 bit integers (up to 4e9 entities). But
the requirement to support numbers up to 1e12 is dictated by the
desire to avoid problems in near future, when computational and
storage power further increases.


### Sections ###

TODO

----------

[Home](Home)
