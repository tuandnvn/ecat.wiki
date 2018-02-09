### Tracking mechanism
ECAT provides a tracking mechanism based on OpenCV implementation of detection algorithm for ARUCO markers.  Users can put different ARUCO markers on different sides of a block so that ECAT can calculate its pose/orientation change over time. In a nutshell, the algorithm looks for parallelograms (demarcated by strong contrast pattern of black and white border) by searching through a gray image. Then it looks for checker pattern after transforming the parallelograms to squares. Searching over the whole image is carried out every 10 frames, whereas for remaining frames, the algorithm looks for space in the neighborhood of the previous frame.

### 2-D mapping to 3-D
ECAT provides mapping back and forth between 2-D boundary-based representation of objects, and 3-D boundary based representation.  Currently it can infer corner coordinates of cubes in 3-D from detected ARUCO markers. It can also infer equation of the geometrical plane of a flat surface (such as the supporting table).

### Annotation 

#### Object annotation
Users can mark the appearance of an object using the object toolbox. Marking the boundary of objects in 2-D can be used to infer object boundary in 3-dimensional by using depth-field data.  

#### 
Annotators may also mark spatial relations between objects. For example, at two blocks are on top of the table. Users can create a link between a block object and the table object, using the Linktobutton on the object tracking panel, and specify the relation between the objects as “on,”  resulting  in  the  creation  of a predicate ON(Block1,Table). ECAT allows annotators to mark subevent relations between events.  