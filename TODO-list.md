### 1) Settting ScintillatorPlane names (currently its not set)  
 When RPCs are created, the ScintillatorPlanes names are not set, which in principle should be set based on the detector name and plane number for detector. For Eg. if DetectorName is MT-1, then its planeNames should be set to MT-1-Plane-0 and MT-1-Plane-1.  

### 2) Using Multihit information  to check the detected event by both Scintillators and RPC **(HIGH PRIORITY)**  
   Currently we are only checking ZEROth element of multihit vector and because of that we may miss some events, 
   the bug is discovered by **IndroNeil, Gargi and Vishal**, when they are checking the event detected by Top and 
   Bottom Scintillator plane, which in in principle should detect all the events, otherwise that trigger event will 
   not be generated.