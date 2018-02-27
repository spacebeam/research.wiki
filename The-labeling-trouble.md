# The labeling trouble

The basic trouble with the labeling approach of scene analysis is that it is too limiting and stultifying a paradigm for vision, in much the same way that resolution is for deduction.

The fundamental principle of resolution that **(not A)** and **(A or B)** together imply B, is occasionally useful.

But attempting to make a uniform resolution proof procedure, to mechanize deduction in a way that cannot be very sensitive to hints, hunches, and a wide variety of higher level knowledge about the particular domain in question is a cul-de-sac.

Similarly, the line and vertex labels are local predicates that are occasionally useful, and are of some mathematical interest in their own right: but the problem of creating a uniform procedure to label arbitrary line drawings is not a central one for vision.

The proper endeavor of vision research is to decide what knowledge should be used to help a vision system to see, and discover methods that make it possible to use such knowledge.

How can one pursue this goal more effectively? There are two kinds of answer.

Abandon the restrictive format of line drawings, so that programs can use information about visual features that are not coded in this form. To this end, a whole field called picture processing has arisen, that studies simple low-level algorithms for picking out regions from visual scenes.

People who study picture processing are however greatly hampered by not knowing what they are processing the picture for: evaluation for the success of a technique is therefore a subject matter, and is often avoided altogether.

The second kind of answer, lying at the opposite end of the spectrum, consists of a more abstract approach to how to represent knowledge in intelligent systems, (Fillmore 1969, Abelson 1973, and Minsky 1973.)

Roughly, the force of these ideas is that knowledge should be organised into quite large chunks, called frames.

We believe that these ideas are exciting because they suggest ways in which a system might be given access to much more knowledge that has been possible; but general theories often skate over the thorny issue of low-leel vision, which are probably mainly responsible for holding up progress in the area.

Our proposal is to combine both approaches!  because this cannot be done in the abstract, we intent to take a particular visual domain, and set out carefully an explicit catalogue of the knowledge that ought to be used by a program trying to see things in it.

We have chosen a world in which most of the important issues of three-dimensional vision are raised, yet which is sufficiently simply that implementing an experimental system is not out of the question.

The world is a Fiscnertechnik construction kit. This is a well-designed set of parts of various shapes and sizes, made of metal or plastic, from which small mechanical assemblies may be constructed: to be able to operate successfully in this world requires a considerable knowledge of spacial relations, and knowledge of shape and of function.

This resume describes briefly how we propose to do this, and sketches the catalogue of knowledge that we hope eventually to obtain, and prove useful. We subdivide the catalogue into MINI-WORLDS, according to the criterion that relations between items in a MINI-WORLD are much denser than between items in different ones.

Because we have a partly procedural model in mind, a MINI-WORLD should be thought of as an active collection of knowledge specialists.

The list of MINI-WORLDS that we offer here, and the partition of knowledge that it represents, is a tentative one.

## Outlines
Our inquiry is basically epistemological, explores the interesting territory between knowledge that one would like to use, and knowledge that is actually available to be used.

People do not take seriously the possibility of extracting blobs, bars, and spots in all kinds of positions and orientations when a clever serial region finder or line extractor will provide much more valuable results in the same time.

The only circumstances in which one even consider doing something like this is if one had several orders of magnitude more computing power available: and if one had it, it is clear that ones basic approach to the problem of vision might be different.

Yet we animals probably do have a great deal of special purpose computing power available for early visual processing.

Perhaps the most powerful idea that it becomes feasible to contemplate is that of running an analysis simultaneously at several different image resolutions.

