### 1) Settting ScintillatorPlane names **(DONE)**  
 When RPCs are created, the ScintillatorPlanes names are not set, which in principle should be set based on the detector name and plane number for detector. For Eg. if DetectorName is MT-1, then its planeNames should be set to MT-1-Plane-0 and MT-1-Plane-1.  

### 2) Using Multihit information  to check the detected event by both Scintillators and RPC **(DONE)**  
   Previously we were only checking ZEROth element of multihit vector and because of that we may miss some events, 
   the bug is discovered by **Indroneil, Gargi and Vishal**, when they are checking the event detected by Top and 
   Bottom Scintillator plane, which in in principle should detect all the events, otherwise that trigger event will 
   not be generated.  
       This is fixed now and also tested by checking that scintillator plane should detect all the triggered events.  

### 3) Modification in visualization scheme
The current visualization scheme (when updated event by event), illuminate only pixel because it needs both X and Y plane should be fired, So it will NOT allow us to illuminate the fired Scintillator because it contains only one plane, and also the length, and breadth of illuminated pixel is HARDCODED corresponds to detector strip, but in principle this should be set based on strip length and breadth. This hardcoding should be removed and those dimensions should be calculated programmatically  

**### 4) Voxelization (for scattering angle)  (TOP PRIORITY)**  
 **[DONE UPTO SOME EXTENT in VOXELATOR class]**  

There is a need to voxelize the t6) Provision to move the target between Detector planes in Z direction  otal volume () , to store the mean of scattering angle that each voxel(corresponding to POCA point) has received. And then each voxel should be filled with the color corresponding to mean scattering angle stored in that voxel. This voxelization needs to be done in the code itself because TH3F is not having this functionality.  

### 5) Some Algorithm to differentiate between different thickness material that gives same scattering angle distribution. **[NOT YET IMPLEMENTED]**    
**{IDEA}** Can be done by Performing a scan of object and inverted object, then calculated the extent of box that contains POCA of these orientation, the length of box in Z direction will be different for diffe6) Provision to move the target between Detector planes in Z direction  rent object of different thickness even if they gave same scattering angle distribution.  

### 6) Provision to move the target between Detector planes in Z direction [NOT YET IMPLEMENTED]     
Currently we are able to reconstruct mainly the top surface. With the provision of movement we will be able to reconstruct the sides, and can get more clear somewhat (NOT fully) complete image of object.