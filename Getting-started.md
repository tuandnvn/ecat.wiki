# ECAT user's guide
1. [[Introduction|Home]]
1. [[Getting Started|Getting-started]]
   1. [Quick start](#quickstart)
   1. [Workspace management](#workspace)
1. [[Capture|capture]]
1. [[Annotation|annotation]]
1. [[Tracking|tracking]]
1. [[Publications|publications]]
1. [[Versions tracking|versions-tracking]]

## Quick start

This short tutorial introduces you to a simple working flow of ECAT. We will create a project that stores multiple sessions, each session should correspond to one capture or one movie clip. 

In particular, this tutorial will show you how to annotate a movie clip (the clip we used in this annotating session is an opening scene of Forrest Gump). 

[Quick start tutorial ](miscellanous/Object_annotation.mp4)

## Workspace management

### Workspace

**WORKSPACE**: Group projects together according to some criteria. 

For example, in an annotation project, one could manage using the following hierarchy:

    ---- Workspace: My_Movie_Annotation
      |------------ Project: Movie_1
          |------------ Session: Clip_1
          |------------ Session: Clip_2      
      |------------ Project: Movie_2
          |------------ Session: Clip_1
          |------------ Session: Clip_2

### Project

**PROJECT**: To store a list of related sessions. A project is basically just a directory under an annotation workspace. When a project is open, it automatically loads all subdirectories as sessions. For example, when we have a set of movie snippets in a movie, we can create a project for the movie and a session for each movie snippet under the movie project.

There is an important factor in how you should manage your workspace, which is that object annotation can be copied across sessions of the same project. Therefore, if you have video clips that share objects, e.g., multiple captured sessions of people using tools in the same environment setup, these semantically should be grouped into the same project. 

### Session

**SESSION**: Session corresponds to either a capture of a scene (using recording function) or a movie clip that can be added. A session needs to be included in one project. There are two ways to create sessions:

1. Right click on Project -> Record session -> Do the recording -> Save: This method works only when we have Kinect sensor to record 3-D capture. 

2. Right click on Project -> New session -> Give it a name -> OK

A typical session includes one movie file, and optionally if captured by Kinect, one depth file, one rig file and one rig scheme file. The metadata of the session is saved into a hidden file in the same directory _files.param_. A sample of metadata file could be seen [[here|Output format sample]]

## Annotation output

The following is an example of annotation XML output of a session. `<files>` stores all video files added into the session. 

`<objects>` stores locations of objects. Notice that the value of `no=10` is not the number of objects, but to keep track of the next object index. `objectType="2D"` means that this object is annotated on a 2-D movie, `generate="MANUAL"` means that this object is manually drawn (cf. `generate="TRACKED"` used for tracking glyph boxes and `generate="PROVIDED"` used for objects representing 3-D tracked human bodies). `shape="Annotator.RectangleObject"` is an attribute of object specifying the type of object (here a rectangle box). `<marker>` has locations of objects across different frames.

`<annotations>` stores event annotations. Each event annotation has a start and an end, a description in `<text>`, and references from text description to objects in `<ref>`. Events can also be linked together. In this example, event _The man offers the nurse some chocolate_ CAUSE event _The nurse shakes her head, a bit apprehensive about this strange man next to her._. 

`<predicates>` stores a set of relations between objects. One can store unary (`SIT(X)`) or binary (`LOOK_AT(X,Y)`) predicates. Predicates can also be used to specify cross-session relations, such as `<predicate frame="0" arguments="2" ids="o7,0009_Forrest_Gump_00.03.25.467-00.03.32.445/o2" q="True" type="IDENTITY(X,Y)" />` means that `o7` in the current session is identical to `o2`.
 
```xml
<?xml version="1.0" encoding="utf-8"?>
<session name="0009_Forrest_Gump_00.03.32.445-00.03.34.862" length="58">
  <files>
    <file>0009_Forrest_Gump_00.03.32.445-00.03.34.862.avi</file>
  </files>
  <objects no="10">
    <object id="o10" name="park" filename="0009_Forrest_Gump_00.03.32.445-00.03.34.862.avi" objectType="2D" generate="MANUAL" color="-65536" borderSize="1" semanticType="" shape="Annotator.RectangleObject">
      <markers>
        <marker type="LOCATION" frame="0">4.200046,129.6,1915.2,817.2</marker>
      </markers>
    </object>
    <object id="o9" name="magazine" filename="0009_Forrest_Gump_00.03.32.445-00.03.34.862.avi" objectType="2D" generate="MANUAL" color="-65536" borderSize="1" semanticType="" shape="Annotator.RectangleObject">
      <markers>
        <marker type="LOCATION" frame="0">861.9,570.6,84.6,57.6</marker>
        <marker type="LOCATION" frame="57">861.9,570.6,84.6,57.6</marker>
      </markers>
    </object>
    <object id="o8" name="box of chocolate" filename="0009_Forrest_Gump_00.03.32.445-00.03.34.862.avi" objectType="2D" generate="MANUAL" color="-65536" borderSize="1" semanticType="" shape="Annotator.RectangleObject">
      <markers>
        <marker type="LOCATION" frame="0">955.5,558.9,81.9,33.3</marker>
        <marker type="LOCATION" frame="57">955.5,558.9,81.9,33.3</marker>
      </markers>
    </object>
    <object id="o7" name="man" filename="0009_Forrest_Gump_00.03.32.445-00.03.34.862.avi" objectType="2D" generate="MANUAL" color="-65536" borderSize="1" semanticType="" shape="Annotator.RectangleObject">
      <markers>
        <marker type="LOCATION" frame="0">1118.4,491.4,129.6,333</marker>
        <marker type="LOCATION" frame="57">1139.948,470.0719,123.0734,358.8022</marker>
      </markers>
    </object>
    <object id="o6" name="woman" filename="0009_Forrest_Gump_00.03.32.445-00.03.34.862.avi" objectType="2D" generate="MANUAL" color="-65536" borderSize="1" semanticType="" shape="Annotator.RectangleObject">
      <markers>
        <marker type="LOCATION" frame="0">852,489.6,115.2,336.6</marker>
        <marker type="LOCATION" frame="57">841.5108,489.6,125.6892,336.6</marker>
      </markers>
    </object>
  </objects>
  <annotations>
    <annotation id="a1">
      <duration startFrame="0" endFrame="57" />
      <text>The nurse shakes her head, a bit apprehensive about this strange man next to her.</text>
      <refs>
        <ref start="0" end="10" refTo="o3" />
        <ref start="57" end="69" refTo="o2" />
      </refs>
      <events />
      <link />
    </annotation>
    <annotation id="a2">
      <duration startFrame="0" endFrame="57" />
      <text>The man offers the nurse some chocolate</text>
      <refs>
        <ref start="0" end="7" refTo="o2" />
        <ref start="15" end="25" refTo="o3" />
        <ref start="30" end="39" refTo="o4" />
      </refs>
      <events />
      <link>
        <linkTo id="a1" type="CAUSE" />
      </link>
    </annotation>
  </annotations>
  <predicates>
    <predicate frame="0" arguments="1" ids="o6" q="True" type="SIT(X)" />
    <predicate frame="0" arguments="1" ids="o7" q="True" type="SIT(X)" />
    <predicate frame="0" arguments="2" ids="o6,0009_Forrest_Gump_00.03.25.467-00.03.32.445/o1" q="True" type="IDENTITY(X,Y)" />
    <predicate frame="0" arguments="2" ids="o9,0009_Forrest_Gump_00.03.25.467-00.03.32.445/o4" q="True" type="IDENTITY(X,Y)" />
    <predicate frame="0" arguments="2" ids="o8,0009_Forrest_Gump_00.03.25.467-00.03.32.445/o3" q="True" type="IDENTITY(X,Y)" />
    <predicate frame="0" arguments="2" ids="o10,0009_Forrest_Gump_00.03.25.467-00.03.32.445/o5" q="True" type="IDENTITY(X,Y)" />
    <predicate frame="0" arguments="2" ids="o7,0009_Forrest_Gump_00.03.25.467-00.03.32.445/o2" q="True" type="IDENTITY(X,Y)" />
    <predicate frame="0" arguments="2" ids="o6,o7" q="True" type="LOOK_AT(X,Y)" />
    <predicate frame="0" arguments="2" ids="o7,o6" q="True" type="LOOK_AT(X,Y)" />
    <predicate frame="36" arguments="2" ids="o6,o9" q="True" type="LOOK_AT(X,Y)" />
  </predicates>
</session>
```