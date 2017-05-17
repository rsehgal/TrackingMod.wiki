###  **1) Removal of Unnecassary points by using an imaginary box (NOT YET IMPLEMENTED)**
In order to confine the tracks position in detector plane, we can consider an imaginary sheared box which will be created using top fired scintillator as top plane of box and bottom fired scintillator as bottom plane of box. Now in the detector plane we should consider only those hit point which lie inside this box, and can safely ignore others which lie outside this imaginary box. This will chop off the unnessasary point related to a track for a particular event. **(Thanks to Vatsal Teraiya)**

###  **2) Tracks Validation need to be done**
**a) Validation using Scintillator planes  (NOT YET IMPLEMENTED)**

In order to validate the tracks we have to prove that we are chosing correct points, for that we can make use of Top and Bottom Scintillator plane. Idea is that we should extend the tracks to Top Scintillator plane and to bottom Scintillator plane and try to find point of intersection and map these geometrical coordinates to the Scintillator number(lets say p) where it hit. Now using the object of our TriggeringPlane class we should try to find out which scintillator fires (let say q). Now if our track is correct then p should be equal to q ie. p=q. This validates the tracks as genuine tracks

**b) Validation using Third RPC.(Waiting for Third detector)**

Third RPC should be inserted between the existing two RPCs, and tracks should be generated only using first and last RPC as we are doing now. If the track is correct then it should pass through the illuminated pixel in third detector.  

### **3) Correct Cluster Size calculation(NOT YET IMPLEMENTED)**  
(i) Currently we are just checking how many total strips are firing in the detector and considering that as cluster size. In reality cluster size calculation should count only the consecutive fired strips (pixels), in that case there are chances of getting multiple cluster (may be due to noise or crosstalk) for an event. So we need of plot of event number v/s number of clusters. The unnecessary clusters then needs to be removed using some intelligent algorithm, so that finally we will get only one genuine cluster and then we can take the centroid of this cluster as our coordinate for track reconstruction.  

**[DONE]**
(ii) There should be a provision to set different cluster size for different types of detectors.
      So Properties class should have a static data member "fClusterSize" and two static functions   
      SetClusterSize(int)  and GetClusterSize()  

### **4) Potential way to calibrate and find errors in physical alignment of detectors through software. (NOT YET IMPLEMENTED)**  
**(Suggestion by Indroneil Kanungo, Vishal Singh, Gargi Kekre)**  
(i) The z-coordinate of each detector is known with satisfactory precision. However, the detector planes might not be aligned with respect to each other. There's 3 possible independent types of errors in alignment, the x and y components of the centre of the detector with respect to the standard coordinate system, and the angle by which it's rotated about that centre. 

(ii) If the appropriate transformation is applied to obtain the exact x,y coordinate of a fired pixel, then it should theoretically increase the number of validated tracks using with another detector of a plane of scintillators.

(iii) If the transformation is represented as a 3D vector, for each transformation, we should get a certain number of validated tracks. If this number is maximum for a particular transformation with arbitrary accuracy and the assumption made in point (ii) is correct ,that transformation should denote the actual error in alignment of the detector.  

### **5) Defining a global reference axis**  
Since all the objects in our setup are not properly aligned w.r.t local origin (the centre of Hodoscope), so there is a need to define global coordinate axes, and then we place all the component w.r.t this global axes. By doing this we can create the same (misaligned) setup in the software, but then all the intersection calculation and mapping from Strip number to Coordinates and vice-versa must be done with respect to global coordinate axes. By doing this we should get more validated tracks.

### **6) Muon Disappearance Algorithm**
http://iopscience.iop.org/article/10.1088/1748-0221/10/05/T05006/pdf  

**7) Imaging the the dead area of detector**    
The detector contains some dead area (space between strips and spacers), it will be great if we are able to image this dead area itself, because if we are able to do that, then we will get more appropriate hit location.

### **8) (A big question) Can we use Unscattered muon ??** 

### **9) Apart from POCA, may be we can try to use Distance of Closest Approach (DOCA), this may particularly be useful for identification of width of object in Z direction**
