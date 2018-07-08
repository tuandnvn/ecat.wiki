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

**PROJECT**: To store a list of related sessions. A project is basically just a directory under an annotation workspace. When a project is open, it automatically loads all subdirectories as sessions. For example, when we have a set of movie snippets in a movie, we can create a project for the movie and a session for each movie snippet under the movie project.

There is an important factor in how you should manage your workspace, which is that object annotation can be copied across sessions of the same project. Therefore, if you have video clips that share objects, e.g., multiple captured sessions of people using tools in the same environment setup, these semantically should be grouped into the same project. 

### Session

**SESSION**: Session corresponds to either a capture of scene (using recording function) or a movie clip that can be added. A session needs to be included in one project. There are two ways to create sessions:

1. Right click on Project -> Record session -> Do the recording -> Save: This method works only when we have Kinect sensor to record 3-D capture. 

2. Right click on Project -> New session -> Give it a name -> OK

A typical session includes one movie file, and optionally if captured by Kinect, one depth file, one rig file and one rig scheme file. The metadata of the session is saved into a hidden file in the same directory _files.param_. A sample of metadata file could be seen [[here|Output format sample]]