1. Introduction
1. [[Getting Started|getting-started]]
1. [[Capture|capture]]
    1. [Record](#record)
1. [[Annotation|annotation]]
1. [[Tracking|tracking]]
1. [[Publications|publications]]
1. [[Versions tracking|versions-tracking]]

## Record

There are two ways to start recording. You can either switch to **Record Tab**, or you can select a **Project** -> **Record session**. If you choose the first way, when you save the recorded session (using the Save button at the right bottom corner), it will save to a new folder. If you choose the second way, it will save as a new session in your selected project.

If you have a Kinect v2 sensor, and have installed Kinect driver on Windows, when you change to recording view, it should show two recording perspectives (RGB and depth) as shown in the following image. Click on the red Record button to start recording, and click on the same button (now show Stop) to stop recording.

[[/images/recording.png|Recording view]]

After the recording is stopped, you can play back the recording to decide if you want to discard or keep it. To keep it, click on **Save** button. 
  
[[/images/recording2.png|Save session]]

### Options

There are a few options that you can change:
- Frame per second (fps), the default is 30. 
- RGB bitrate, the default is 500000.  
- Show rigs: show body skeleton as tracked by Kinect API.
- Capture rigs: save body skeleton into XML file.