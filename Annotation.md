1. Introduction   
1. [[Getting Started|getting-started]]
1. [[Capture|capture]]
1. [[Annotation|annotation]]
   1. [Annotation GUI](#annotation-gui)
   1. [Object annotation](#object-annotation)
   1. [Object relation annotation](#object-relation-annotation)
   1. [Event annotation](#event-annotation)
1. [[Tracking|tracking]]
1. [[Publications|publications]]
1. [[Versions tracking|versions-tracking]]

## Annotation GUI

**Object Panel**

_Select_: Select the object

_Remove_: Delete the object

_Generate 3D_: Only work for object annotated in a 3-D capture

[[/images/objectPanel.png|Object Panel]]

**Object Properties**

_Generate type_: Either MANUAL, TRACKED or PROVIDED.

_Semantic type_: Type of an object. Currently you can provide it in a free-text form.

[[/images/objectProperties.png|Object Properties]]

**Object Toolbox**

_Add_: Add the currently drawing shape to be an object. An object bar is added to **object panel**.

_Edit_: Edit the selected object.

_Delete_: Delete the selected object.

_Add location_: Add a new object bounding box at a frame. A location marker will be added to the object bar in **object panel**.

_Delete at frame_: Mark that the object doesn't exist at a frame. 

_Delete marker_: Remove the object bounding box at a frame. Remove the corresponding location marker in **object panel**.

_Link to_: Create predicates binding to this object.

[[/images/objectToolbox.png|Object Toolbox]]

**Predicate Panel**

Show the predicates that currently holding at this frame. By default, it exhibits a temporal behavior. If a predicate A is marked a frame x, A holds at frame y if `y>x`, until it is marked to be `NOT A`.

[[/images/predicatePanel.png|Predicate Panel]]

**Add Predicate Window**

[[/images/addPredicate.png|Add predicate Window]]

**Event Panel**

_Add+_: Add a new event

_Link to_: Link between different events.

_Save/Edit_: For simplicity, an event annotation needs to be switched to editing mode for modification.

_Remove_: Remove event

_Find objects_: Automatically find references to objects in the session by matching objects' names (case insensitive).

[[/images/eventPanel.png|Event Panel]]

**Event Properties**

[[/images/eventProperties.png|Event Properties]]

## Object annotation

Annotating objects is made by users manually drawing locations and shapes of objects in a movie frame. There are 2 types of shapes that can be drawn, a rectangle box and a polygonal box. 

### Rectangle and polygonal box annotation

[[/images/box.png|Object bounding annotation]]

Please watch this video ([Drawing object boundary box](https://github.com/tuandnvn/ecat/tree/master/miscellanous/Object_boundary.mp4)) for a tutorial on how to annotate rectange and polygonal-boundary objects.

Marking the boundary of objects in 2-D can be used to infer object boundary in 3-D space by using depth-field data.

## Object relation annotation 

### Define Predicates

Relations among objects are created by users predefining a set of predicates. There are two types of predicates, unary and binary. For example, to annotate human activities, we can use a set of unary predicates, such as STAND, SIT, WALK, RUN, and a set of binary predicates such as LOOK_AT, POINT_AT, USE, HOLD etc.

### Define Constraints

Unique constraint:
UNIQUE='PREDICATE'(X, #Y) requires Y to be unique at any time
Mutually exclusive for unary predicates
EXCLUSIVE='PREDICATE1'(X) # 'PREDICATE2'(X)

Examples of Constraints for human activities:

One person can only point at a single object at a time

> UNIQUE=POINT_AT(X, #Y)

One person can only take a single posture at a time

> EXCLUSIVE=WALK(X) # RUN(X) # SIT(X) # STAND(X)

[[/images/optionForm.png|Object relations and contraints]]

### Add Predicates for Objects

Let's say you want to add predicate for POINT_AT(o1, o2)

**Select object** o1 -> **Edit** -> **Link to** -> Choose PREDICATE type = POINT_AT, Link to object = o2 

## Event annotation

Please watch this video ([Event annotation](https://github.com/tuandnvn/ecat/tree/master/miscellanous/Event_annotation.mp4)) for a tutorial on how to annotate events and actions, as well as their participants by linking to annotated objects.

Note that this tutorial is created in ECAT 0.1, but the procedure should not be changed much in later releases.

### Define Event Predicates

Defining event-event relations is very similar to defining object-object relations, using Options panel.

[[/images/eventPredicatePanel.png|Event relations]]

## Q&A

1. _How do I select an object?_

There are two ways you can select an object, either by moving to a frame that the object exists, and clicking inside the bounding shape, or by selecting on the object bar panel.

2. _Can I annotate an object that appears in some frames, then disappear, then appear again?_

Yes, you can. Add the object boundary at the frame it appears, then move to the frame it disappears, **Select** -> **Edit** -> **Delete at frame**. Move to the frame it appears again **Select** -> **Edit** -> **Add location**, it will appear with the bounding box at the same location as it is before removed. 

3. _Can I mark an event that is comprised of multiple segments?_

No, currently you couldn't do that.
