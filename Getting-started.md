# ECAT user's guide
1. [[Introduction|Home]]
1. [[Getting Started|Getting-started]]
   1. [Quick start](#quickstart)
   1. [Workspace management](#workspace)
1. [[Functionality|Functionality]]
1. [[Capture with Microsoft-Kinect|Capture]]
1. [[Annotation|Annotation]]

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

**PROJECT**: To store a list of related sessions. For example, a list of sessions storing snippets clipped from a movie. In the system, project is a directory with a "PROJECT_NAME.project" metadata file that list all its included session names. 

### Session

**SESSION**: Session corresponds to either a capture of scene (using recording function) or a movie clip that can be added. A session needs to be included in one project. There are two ways to create sessions:

1. Right click on project -> Record session -> Do the recording -> Save

2. Right click on project -> New session -> Give it a name -> OK

The typical session includes one movie file, and optionally if captured by Kinect, one depth file, one rig file and one rig scheme file. The metadata of the session is saved into a hidden file in the same directory _files.param_. A sample of metadata file could be seen [[here|Output format sample]] 