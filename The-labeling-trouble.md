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

One of our objectives is to study how to make use of this kind of knowledge about a visual scene, with the ultimate intention of formulating a prescription for a piece of hardware capable of providing it. (Note this was 1973!)

Our second principal interest arises because the world is basically 3-dimensional, and so if the system is to be able to handle a large amount of knowledge about the world, a decision has to be made rather early about whether to represent such knowledge in a 2-D knowledge solely about appearance or in a 3-D language.

A major theme runing thorugh our approach, and one that we shall try to justify, is that the representation of visual objects should be translated into 3-D language as soon as possible.

Thus we distinguish between that we call a VIEW of an object, and an underlying 3D model of that object.

The VIEW is a perpheral mini-world in which low level visual routines can leave assertions about what they see outside.

The VIEW knows about the possible different directions away from the viewer, which directions are near which other directions, and it has a crude knowledge about distance away from the viewer. (It seems familiar to the camera in a 3-D engine) 

Closely associated with this world are other mini-worlds that can describe two-dimensional shape, movement, colour, and disparity between e.g the images on two cameras leaving their information bound to the names of directions in the view.

The view is thus like a canvas on which these features are painted to be studied and interrogated by more central routines.

The final ingredient of the view is the CUE. One form of CLUE is a particular combination of predicates, which can be bound to the view and which suggests the presence of a particular 3-D structure.

## Clues
Such CLUES are like masks that act as triggers to specific central 3-D representations, and cause them to ask particular questions to try to verify that they represent is actually visible.

3-D models are arranged into a number of mini-worlds: the first concern descriptions of primitive 3-D shapes, and later ones, the elaboration of these into representations of the objects with the system has to deal.

Each 3-D model has its set of triggers, e.g the CUES from the VIEW mini-worlds, and a body of code that it will try to execute if it is triggers, ranging from low resolution visual CUES, through high resolution clues that detect a particular detail, to clues arrived at from a guess at the whole object. Notice that triggers are simply special ways of using an important kind of knowledge, akin to the role that features play in a systematic grammar for natural language (Halliday 1968).

3D models are designed to suicide as early as possible, if they are inappropriate: and should be regarded as specific suggestions about how to see the information that caused their activation.

Knowledge about the failure of a 3-D model can act as a trigger to other 3D models, yet another kind of information that the system must be able to use. It is a basic philosophy of the system that the 3-D representations of the world are what the system "remembers", and what it tries to maintain consistent with the information bound to the VIEW.

Our insistence of using 3D models for the basic representation of objects does not preclude the use of catalogues of appearances of objects from different viewpoints.

Indeed we regards knowledge about appearances as indispensable kinds of CLUE.

## Plans
It is helpful to introduce a tentative basic unit of organization of knowledge, called a PLAN! a 3-D model is a particular type of PLAN.

A plan consists of code that serves the following three purposes:

1. A trigger, that defines the circumstances in which the plan is run. The trigger defines the CLUES for the plan, and a given CLUE may depend on more than one circumstance. Furthermore, clues may be armed by particular circumstances, so that information that in one context fails to elicit a particular plan, in more suggestive circumstances will succeed.

2. A body of code that runs when the plan is triggered. The body can apply further tests to see if the plan is really applicable and otherwise record its impressions of the situation in which it is being executed. It can contain other kinds of information, like what to do if the plan fails, and how to acquire more information about something the plan ran successfully on.

PLANS are derived from a mixture of sources: from the "state vectors" of McCarthy (1964), from PLANNER-69, from an unpublished character recognition program that uses PLANS to represent the characters (Blomfied, Marr & Mollison 1972) and from ideas that come under the general heading of frame theory (Minsky 1973).

Finally, at the risk of offending purists, we would like to mention that scattered over clinical and neurophysiological literature are hints that the mechanisms of masks, clues, and underlying 3-D representations that we organized into small theory of recognition, may have fairly closely corresponding analogs in primate and in Human visual systems.

When we know in more detail the kinds of assertions that are useful for 3-D representations, it may be possible to formulate a succinct and concrete hypothesis about the kind of single unit response that one would expect from cells in the relevant occipito-parietal regions.

Hypothesis of this kind are extremely difficult, but not quite impossible, to formulate: they are however comparatively easy to test.
