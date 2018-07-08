# Quick start

This short tutorial introduces you to a simple working flow of ECAT. We will create a project that stores multiple sessions, each session should correspond to one capture or one movie clip. 

In particular, this tutorial will show you how to annotate a movie clip (the clip we used in this annotating session is an opening scene of Forrest Gump). 

[Quick start tutorial ](miscellanous/Object_annotation.mp4)

# Annotation view

## Session

**SESSION**: Session corresponds to either a capture of scene (using recording function) or a movie clip that can be added. A session needs to be included in one project. There are two ways to create sessions:

1. Right click on project -> Record session -> Do the recording -> Save

2. Right click on project -> New session -> Give it a name -> OK

The typical session includes one movie file, and optionally if captured by Kinect, one depth file, one rig file and one rig scheme file. The metadata of the session is saved into a hidden file in the same directory _files.param_. A sample of metadata file could be seen [[here|Output format sample]] 

## Project

**PROJECT**: To store a list of related sessions. For example, a list of sessions storing snippets clipped from a movie. In the system, project is a directory with a "PROJECT_NAME.project" metadata file that list all its included session names. 

## Workspace

**WORKSPACE**: Group projects together according to some criteria. 

For example, in an annotation project, one could manage using the following hierarchy:

    ---- Workspace: My_Movie_Annotation
      |------------ Project: Movie_1
          |------------ Session: Clip_1
          |------------ Session: Clip_2      
      |------------ Project: Movie_2
          |------------ Session: Clip_1
          |------------ Session: Clip_2



# Detailed tutorials for 2-D movies

# Detailed tutorials for capturing, annotating and processing on 3-D environment using Microsoft Kinect.
Welcome to the ECAT wiki!

ECAT is a open source tool to capture and annotate events.

The tool is free to use according to MIT license. Please site the following paper if you use it for your research.

    Tuan Do, Nikhil Krishnaswamy, and James Pustejovsky. "ECAT: Event Capture Annotation Tool." Interoperability for Semantic Annotation (ISA) 2016, Portoroz, Slovenia. May 28, 2016.


