1. Introduction   
1. [[Getting Started|getting-started]]
1. [[Capture|capture]]
1. [[Annotation|annotation]]
   1. [Object annotation](#object-annotation)
   1. [Object relation annotation](#object-relation-annotation)
   1. [Event annotation](#event-annotation)
1. [[Tracking|tracking]]
1. [[Publications|publications]]
1. [[Versions tracking|versions-tracking]]

## Object annotation

Annotating objects is made by users manually drawing locations and shapes of objects in a movie frame. There are 2 types of shapes that can be drawn, a rectangle box and a polygonal box. 

### Rectangle and polygonal box annotation

![AA](https://github.com/tuandnvn/ecat/tree/master/miscellanous/box.png)
![Object bounding annotation](https://github.com/tuandnvn/ecat/tree/master/miscellanous/box.png)

Please watch this video ([Drawing object boundary box](https://github.com/tuandnvn/ecat/tree/master/miscellanous/Object_boundary.mp4)) for a tutorial on how to annotate rectange and polygonal-boundary objects.

Marking the boundary of objects in 2-D can be used to infer object boundary in 3-D space by using depth-field data.

## Object relation annotation

![Define object relations and relation constraints](https://github.com/tuandnvn/ecat/tree/master/miscellanous/optionForm.png)

### Predicates

Relations among objects are created by users predefining a set of predicates. There are two types of predicates, unary and binary. For example, to annotate human activities, we can use a set of unary predicates, such as STAND, SIT, WALK, RUN, and a set of binary predicates such as LOOK_AT, POINT_AT, USE, HOLD etc.

### Constraints

Unique constraint:
UNIQUE='PREDICATE'(X, #Y) requires Y to be unique at any time
Mutually exclusive for unary predicates
EXCLUSIVE='PREDICATE1'(X) # 'PREDICATE2'(X)

Examples of Constraints for human activities:

One person can only point at a single object at a time

> UNIQUE=POINT_AT(X, #Y)

One person can only take a single posture at a time

> EXCLUSIVE=WALK(X) # RUN(X) # SIT(X) # STAND(X)

## Event annotation

Please watch this video ([Event annotation](https://github.com/tuandnvn/ecat/tree/master/miscellanous/Event_annotation.mp4)) for a tutorial on how to annotate events and actions, as well as their participants by linking to annotated objects.

Note that this tutorial is created in ECAT 0.1, but the procedure should not be changed much in later releases.
